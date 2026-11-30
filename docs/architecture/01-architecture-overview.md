# 1. Architecture Overview

## 1.1 What the compiler is, and is not

The Luna Script compiler is a **batch, ahead-of-time translator** from Luna Script
source to MoIR module images. It is not a runtime, not a package registry, not an
editor, and not an execution engine. It does not embed MoonLn; it produces an
artifact MoonLn can verify.

Three consequences follow, and they shape every subsystem:

1. **The compiler can run with no MoonLn installed.** MoonLn is needed only by
   integration tests and by the user's deployment.
2. **The verifier is the arbiter.** The compiler must never assume acceptance; it
   validates against a declared target profile and against the published
   conformance vectors.
3. **The compiler is deterministic by construction.** Same inputs, same bytes, on
   every supported platform.

## 1.2 The pipeline

```
              ┌──────────────────────────── shared infrastructure ────────────────────────────┐
              │ source manager · spans · diagnostics · interning · deterministic collections  │
              └────────────────────────────────────────────────────────────────────────────────┘

 .luna files
     │
     ▼
┌──────────────┐   tokens    ┌──────────────┐   lossless CST   ┌────────────────────┐
│    Lexer     │────────────▶│   Parser     │─────────────────▶│   Untyped AST      │
└──────────────┘             └──────────────┘                  └─────────┬──────────┘
                                                                         │
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ Name resolution · namespaces · imports          │
                                              │ (module graph, declaration tables)              │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │ resolved AST
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ Semantic analysis · type checking · inference   │
                                              │ desugaring · definite assignment · const eval   │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │ typed HIR
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ Luna IR construction (CFG + SSA, typed)         │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │ LIR
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ Luna IR validation (independent verifier)       │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │ validated LIR
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ Optimization passes (LIR → LIR)                 │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │ optimized LIR
                                              ┌──────────────────────────▼─────────────────────┐
                                              │ MoIR lowering + emission (target profile)       │
                                              └──────────────────────────┬─────────────────────┘
                                                                         │
                                            .moir image  +  manifest  +  source-map sidecar
                                                                         │
                                                                         ▼
                                                    MoonLn: decode → verify → load → execute
```

Each arrow is a **versioned internal contract**. A stage may only consume the
previous stage's published data type; it may not reach back into an earlier stage's
mutable state. This is what makes the pipeline testable stage by stage and
replaceable by derivatives.

## 1.3 Stage contracts at a glance

| Stage | Consumes | Produces | May fail? | Side effects |
| --- | --- | --- | --- | --- |
| Source management | bytes, path/virtual id | `SourceFile`, `Span`, line index | yes (I/O, encoding) | reads files only |
| Lexer | `SourceFile` | `Token` stream + trivia | yes (recoverable) | none |
| Parser | tokens | lossless CST + `Ast` facade | yes (recoverable) | none |
| Name resolution | AST + module graph | resolved AST, symbol tables | yes (recoverable) | none |
| Semantic analysis | resolved AST | typed HIR, side tables | yes (recoverable) | none |
| Type checking | HIR expressions/declarations | typed HIR, coercions | yes (recoverable) | none |
| LIR construction | typed HIR | `LirModule` | yes (internal error) | none |
| LIR validation | `LirModule` | validated `LirModule` | yes (defect) | none |
| Optimization | validated LIR | LIR | no (must preserve semantics) | none |
| MoIR emission | LIR + `TargetProfile` | bytes + manifest + map | yes (unsupported target) | writes artifacts only |
| Driver | CLI/config | exit status, artifacts, diagnostics | yes | filesystem |

"Recoverable" means the stage records a diagnostic and continues so that one
compile reports many errors. "Defect" means the stage found an internal
inconsistency; this is a compiler bug, not a user error, and is reported as such.

## 1.4 Invariants

These are architectural rules, not style preferences. They are enforceable by a
dependency checker (see [03-rust-workspace.md](03-rust-workspace.md)).

| ID | Invariant |
| --- | --- |
| I-1 | **One direction.** No stage depends on a later stage. `lunasc-syntax` never mentions types; `lunasc-ir` never mentions MoIR opcodes. |
| I-2 | **No invented target capability.** The backend emits only constructs present in the `TargetProfile` and the published format specification. Unsupported constructs are a compile-time diagnostic, never a best-effort encoding. |
| I-3 | **Semantics before shape.** No optimization may change observable behaviour; every pass is either proven semantics-preserving or gated behind an explicit, documented option. |
| I-4 | **Spans survive.** Every AST node, HIR node, and LIR instruction carries a source span, so every diagnostic and every emitted source-map entry can name Luna source. |
| I-5 | **Determinism.** No output depends on hash-map iteration order, wall-clock time, filesystem order, locale, or thread scheduling. |
| I-6 | **No ambient authority.** The compiler performs no network access and grants no capability; it records requests. |
| I-7 | **The runtime is external.** No crate in the compiler links MoonLn internals. The boundary is bytes and, in tests, the C ABI. |
| I-8 | **Safe Rust by default.** Compiler crates forbid `unsafe`; any exception requires an ADR and a `SAFETY:` justification. |
| I-9 | **Derivatives are first-class, not forks.** Extension points are public traits; no derivative needs to patch a shared crate. |
| I-10 | **Diagnostics are an API.** Every diagnostic has a stable code, a span, and a machine-readable form. |

## 1.5 Cross-cutting services

Three services are used by every stage and therefore live below them:

### Diagnostics

A single `Diagnostic` type: severity, stable code (`LS####`), primary span, zero or
more labelled secondary spans, notes, and optional machine-applicable suggestions.
Stages *emit* diagnostics; only the driver *renders* them (human, JSON, SARIF). No
stage formats text for humans.

### Source and spans

`SourceManager` owns file contents and a compact `Span { file: FileId, start: u32,
end: u32 }`. Line/column mapping is computed on demand from a per-file line index.
All offsets are byte offsets into validated UTF-8; column modes (byte, UTF-8 scalar,
UTF-16) are a rendering concern for IDE and interop consumers, not a semantic one.

### Interning and deterministic collections

Symbols, type constructors, and string literals are interned. Any map that can
affect output is an ordered map or is explicitly sorted before emission. This is
the mechanism behind invariant I-5.

## 1.6 The failure model

| Class | Example | Reported as | Continues? |
| --- | --- | --- | --- |
| User error | unknown name, type mismatch | diagnostic with `LS` code | yes, recover and report more |
| Unsupported target | program needs calls, MoIR v0 has none | diagnostic naming the target limitation | yes for other modules; this module is not emitted |
| Environment error | unreadable file, bad manifest | driver-level error | no for that unit |
| Internal defect | SSA dominance violation after construction | `internal compiler error` with IR dump | no |

The distinction matters because the first three are the user's problem and must be
actionable; the fourth is the compiler's problem and must be reproducible from a
dumped artifact.

## 1.7 Performance posture

Performance is a priority, but the architecture optimizes for **predictable** cost
before peak speed:

* single-pass lexer and recursive-descent parser with no backtracking;
* arena allocation for syntax and HIR nodes, so traversal is cache-friendly and
  destruction is bulk;
* one SSA/CFG IR rather than a chain of IRs, to avoid repeated whole-program
  rebuilds;
* parallelism at the **module** boundary first (independent modules compile
  independently), with intra-module parallelism deferred until measured;
* no global mutable state, so modules can compile concurrently without locks.

Targets are not asserted here. They are to be measured, the way MoonLn measured its
interpreter, and recorded before any performance claim is made.

## 1.8 Compatibility surfaces

The architecture keeps four compatibility questions separate, because conflating
them is how ecosystems fragment:

| Surface | Question | Owner | Mechanism |
| --- | --- | --- | --- |
| **Language compatibility** | Is this valid Luna Script? | Language spec | grammar + semantics + conformance suite |
| **MoIR compatibility** | Can MoonLn verify and run this? | MoonLn | MoIR version + verifier + conformance vectors |
| **Derivative compatibility** | Does this derivative accept the base subset? | Derivative governance | L1/L2/L3 claims, base suite |
| **External interop** | Can this call Rust/C#/C++/JS? | Derivative or AppMoon | explicit ABI adapters, outside the core |

Native Luna Script has the deepest path on the second surface. A derivative may
trade that depth for a different interop story without weakening the core.

## 1.9 Why this shape

Three alternatives were considered and rejected:

| Alternative | Why rejected |
| --- | --- |
| AST → MoIR directly | No place to optimize, no target-independent validation, and diagnostics would be expressed in stack-machine terms. It also makes derivative reuse impossible. |
| Many IRs (HIR, MIR, LIR, …) from day one | Real, but premature. Typed HIR already plays the HIR role; adding a second lowering IR before there is an optimizer that needs it is cost without evidence. |
| Link `moonln-core` and reuse its decoder/verifier | Couples compiler releases to runtime internals, contradicts the runtime's own ownership split, and makes the compiler unable to build without the runtime. Emitting bytes and testing against published vectors is the contract MoonLn itself documents. |

The chosen shape has exactly two representations between source and target: a
**typed tree** (the semantic model) and **Luna IR** (SSA/CFG). That is the smallest
number that still supports optimization, diagnostics, and derivative interchange.
