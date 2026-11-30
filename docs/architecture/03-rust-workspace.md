# 3. Rust Workspace Proposal

## 3.1 Is a workspace justified?

**Yes, but a small one.** A single crate would be simpler to start, and for a
three-month prototype it would be the right answer. This project is not a
prototype: it must host a language family, enforce architectural boundaries for
years, and let derivatives depend on stable sub-surfaces without depending on the
whole compiler.

The workspace is justified by **three** specific boundaries, not by a desire for
many crates:

1. **Abstraction-neutral infrastructure** must be usable by a derivative whose
   language has nothing in common with Luna Script. That forces a crate that
   contains no Luna-specific concept.
2. **The MoIR contract** changes on MoonLn's schedule, not the language's. Isolating
   it means a MoIR version bump touches one crate.
3. **The extension API** must be a stable facade. If derivatives depend on internal
   crates, every internal refactor is a breaking change.

Every other split is deferred. The rule is: **a crate exists to enforce a boundary
that would otherwise be violated, not to organise files.**

## 3.2 Proposed crates

| Crate | Kind | Purpose | Depends on |
| --- | --- | --- | --- |
| `lunasc-base` | lib | Spans, source manager, diagnostics, interning, deterministic collections, arenas | `std` only |
| `lunasc-syntax` | lib | Lexer, lossless CST, AST facade, parser for the base language | `lunasc-base` |
| `lunasc-semantics` | lib | Name resolution, module graph, type system, HIR, semantic checks | `lunasc-base`, `lunasc-syntax` |
| `lunasc-ir` | lib | LIR data model, builder, validator, textual form, LIR passes | `lunasc-base`, `lunasc-semantics` (types only) |
| `lunasc-moir` | lib | MoIR format model, encoder/decoder, target profiles, conformance vectors | `lunasc-base`, `lunasc-ir` |
| `lunasc-api` | lib | Stable extension facade: traits, config, re-exports | all of the above |
| `lunasc-driver` | lib + bin | Pipeline assembly, build graph, manifests, CLI, diagnostic rendering | all production crates (it is the assembly point) |
| `lunasc-testkit` | lib (dev) | Snapshots, assertions, conformance/differential runners, fuzz entry points | all |
| `xtask` | bin (dev) | Architecture checks, fixture regeneration, release tasks | `std` only |

Seven library crates plus two dev-only crates. That is the ceiling for the initial
architecture; new crates require an ADR and a named boundary.

### Dependency graph

```
                         ┌──────────────┐
                         │ lunasc-base  │
                         └──────┬───────┘
              ┌─────────────────┼──────────────────┐
              ▼                 ▼                  ▼
      ┌──────────────┐  ┌───────────────┐  ┌──────────────┐
      │lunasc-syntax │  │lunasc-testkit │  │   xtask      │
      └──────┬───────┘  └───────────────┘  └──────────────┘
             ▼
      ┌──────────────────┐
      │lunasc-semantics  │
      └──────┬───────────┘
             ▼
      ┌──────────────┐
      │  lunasc-ir   │
      └──────┬───────┘
             ▼
      ┌──────────────┐
      │ lunasc-moir  │
      └──────┬───────┘
             ▼
      ┌──────────────┐        ┌──────────────────┐
      │  lunasc-api  │◀───────│  derivatives     │
      └──────┬───────┘        └──────────────────┘
             ▼
      ┌──────────────┐
      │lunasc-driver │
      └──────────────┘
```

The diagram is simplified: `lunasc-testkit` (dev-only) may use every crate, and
`xtask` is `std`-only. No production crate may depend "upward".
`lunasc-moir` must never be imported by `lunasc-semantics`; `lunasc-ir` must never
be imported by `lunasc-syntax`.

## 3.3 Crate specifications

### `lunasc-base` — abstraction-neutral infrastructure

**Purpose.** Everything that has no opinion about Luna Script: locations,
diagnostics, interning, deterministic containers, arena helpers, small numeric
utilities.

**Public API (proposed).**
`FileId`, `Span`, `SourceManager`, `SourceFile`, `LineIndex`, `Diagnostic`,
`DiagnosticCode`, `Severity`, `Label`, `Suggestion`, `Interner<T>`, `OrderedMap`,
`Arena<T>`, `TextEdit`.

**Internal responsibilities.** UTF-8 validation, line-index construction,
diagnostic ordering (stable sort by file, start, code), interning storage.

**Dependencies.** `std` only. If Unicode identifiers are approved, a single small,
audited dependency (`unicode-ident`) is added **here**, not scattered.

**Testing.** Unit tests for span arithmetic, line/column at boundaries (empty file,
no trailing newline, CRLF, multi-byte UTF-8), interner stability, deterministic
ordering under shuffled insertion.

**Must not contain.** The words "Luna", "namespace", "function", "MoIR".

---

### `lunasc-syntax` — lexer, CST, AST, parser

**Purpose.** Source text in, syntax tree and syntax diagnostics out, for the base
language.

**Public API.** `Lexer`, `Token`, `TokenKind`, `Cst`, `NodeId`, `Ast`, node types,
`Parser`, `parse_file`, `ParseResult`.

**Internal responsibilities.** Token scanning, trivia attachment, recursive-descent
parsing, error recovery, CST construction, AST facade construction.

**Dependencies.** `lunasc-base`.

**Testing.** Token snapshots; CST round-trip (tree → source text must equal input
byte for byte); parser snapshots for valid and invalid inputs; recovery tests
asserting the *next* construct still parses; fuzz target asserting no panic and no
infinite loop.

**Must not contain.** Types, symbols, or target knowledge.

---

### `lunasc-semantics` — names, modules, types, HIR

**Purpose.** Resolve names, build the module graph, type-check, and produce typed
HIR.

**Public API.** `ModuleGraph`, `ModuleResolver`, `Resolver`, `TypeSystem` trait,
`BaseTypeSystem`, `Hir`, `DefId`, `TypeId`, `SemanticConfig`, `check_module`.

**Internal responsibilities.** Two-phase resolution, scope management, import
resolution, bidirectional type checking, unification, coercion insertion,
desugaring, const evaluation, definite-assignment analysis.

**Dependencies.** `lunasc-base`, `lunasc-syntax`.

**Testing.** Name-resolution tests (shadowing, forward references, cycles,
ambiguity); type tests including explicit ambiguity failures; HIR snapshots;
property test that every expression in a successful check has a `TypeId`; negative
tests asserting the exact diagnostic code.

**Must not contain.** LIR or MoIR concepts.

---

### `lunasc-ir` — Luna IR

**Purpose.** The single SSA/CFG intermediate representation, its builder, its
validator, and its passes.

**Public API.** `LirModule`, `Function`, `Block`, `ValueId`, `Inst`, `Terminator`,
`LirType`, `LirBuilder`, `validate`, `Pass`, `PassManager`, `print_lir`,
`parse_lir` (for tests).

**Internal responsibilities.** SSA construction from HIR, dominance bookkeeping,
type table, span propagation, textual round-trip, pass scheduling.

**Dependencies.** `lunasc-base` and the **type table interface** from
`lunasc-semantics` (not its parser or resolver).

**Testing.** Validator negative tests, one per rule; builder tests asserting
dominance; textual round-trip; pass tests asserting semantics preservation on a
corpus; property test that `parse(print(m))` validates iff `m` validates.

**Must not contain.** MoIR opcodes, intrinsic numbers, ABI types.

**Dependency note.** Depending on `lunasc-semantics` for `TypeId` creates a
coupling. The alternative is a tiny `lunasc-types` crate. It is **not** proposed
initially, because one type-table interface is not yet a proven boundary; if
derivatives need LIR without the base type system, that is the trigger to split it.

---

### `lunasc-moir` — the runtime contract

**Purpose.** Model, encode, and decode MoIR; hold target profiles; own the
conformance vectors.

**Public API.** `MoIRVersion`, `MoIRModule`, `MoIRInstr`, `TargetProfile`,
`MoIRLimits`, `encode`, `decode`, `verify_v0` (a mirror used for self-checks),
`ConformanceVector`.

**Internal responsibilities.** Byte-exact little-endian encoding, canonical form,
version dispatch, profile validation, conformance-vector parsing.

**Dependencies.** `lunasc-base`, `lunasc-ir`.

**Testing.** Encode/decode round-trip; byte-exact golden images for all 16
published MoonLn vectors; decoder negative tests for magic, version, flags,
truncation, trailing bytes, unknown opcode; limit tests at `limit−1`, `limit`,
`limit+1`; property test that decoding never panics.

**Must not contain.** Language rules. A construct the target cannot express is
reported by the *lowering* layer, not by inventing an opcode here.

**Critical constraint.** `verify_v0` is a **test mirror**, not the authority. The
authority is MoonLn's verifier. The mirror exists so the compiler can fail fast and
give a better message, and it is tested against the published vectors. If the two
disagree, MoonLn is right.

---

### `lunasc-api` — the extension facade

**Purpose.** The only crate a derivative should depend on.

**Public API.** The traits in
[05-derivative-architecture.md](05-derivative-architecture.md), configuration
types, and curated re-exports of the data types those traits mention.

**Internal responsibilities.** Trait definitions, default implementations,
version constants for the extension surface.

**Dependencies.** All shared crates.

**Testing.** A compile-only "contract test" crate that implements every trait in
the smallest possible way, so a breaking change to the extension surface fails CI.

**Must not expose.** Internal builder fields, private modules, or anything not
needed to implement a trait.

---

### `lunasc-driver` — orchestration and CLI

**Purpose.** Turn a project into artifacts: load manifest, resolve modules, run
stages, render diagnostics, write outputs, set exit codes.

**Public API.** `compile_project`, `CompileOptions`, `CompileResult`,
`DiagnosticRenderer`, CLI `lunasc`.

**Internal responsibilities.** Stage sequencing, parallelism at module granularity,
incremental cache, artifact writing, exit-code policy, `--emit` selection.

**Dependencies.** `lunasc-api`.

**Testing.** Process-level CLI tests (exit codes, stdout/stderr separation,
`--emit`), end-to-end fixtures, determinism test compiling twice and comparing
bytes, failure-path tests.

---

### `lunasc-testkit` — testing infrastructure (dev only)

**Purpose.** Make every other crate testable without duplicating harness code.

**Public API.** `assert_diagnostic`, `assert_no_diagnostics`, `snapshot`,
`compile_fixture`, `ConformanceRunner`, `DifferentialRunner`, `fuzz_targets`.

**Dependencies.** All crates, as a dev-dependency only.

---

### `xtask` — repository automation (dev only)

**Purpose.** Enforce architecture and regenerate fixtures, with no external
dependency.

**Responsibilities.** Parse workspace `Cargo.toml` files and fail on a forbidden
dependency edge; verify the extension-surface contract crate builds; regenerate
golden MoIR images from fixtures; check that every diagnostic code has a test.

**Why not a script?** MoonLn's `tools/archcheck` demonstrates the value: an
architectural rule that is not executable is a comment. A small std-only `xtask`
keeps it dependency-free and cross-platform.

## 3.4 Dependency policy

| Rule | Rationale |
| --- | --- |
| `lunasc-base`, `lunasc-syntax`, `lunasc-semantics`, `lunasc-ir`, `lunasc-moir` use `std` only at first | Supply-chain surface, reproducibility, and auditability. |
| At most one Unicode identifier dependency, in `lunasc-base` | Correct UAX #31 behaviour without scattering Unicode tables. |
| No `serde` in core crates | Deterministic hand-written JSON is small and avoids derive-generated code and version churn. |
| `serde`/`serde_json` allowed only in `lunasc-driver` if hand-written JSON proves error-prone | Keeps the boundary at the edge. |
| No async runtime | The compiler is CPU-bound; parallelism uses scoped threads. |
| No `unsafe` in any crate | Enforced by crate-level `#![forbid(unsafe_code)]`. |
| Every dependency is pinned in `Cargo.lock` and audited | Reproducible builds. |
| No build scripts unless unavoidable | Build scripts are an unreviewed execution surface. |

## 3.5 Proposed layout

```text
lunasc/
├── Cargo.toml                  # [workspace] members, lints, profiles
├── Cargo.lock                  # committed
├── rust-toolchain.toml         # pinned toolchain
├── rustfmt.toml
├── clippy.toml
├── deny.toml                   # dependency policy
├── AGENTS.md
├── README.md
├── docs/
│   └── architecture/           # this proposal
├── crates/
│   ├── lunasc-base/
│   ├── lunasc-syntax/
│   ├── lunasc-semantics/
│   ├── lunasc-ir/
│   ├── lunasc-moir/
│   ├── lunasc-api/
│   ├── lunasc-driver/
│   └── lunasc-testkit/
├── tests/
│   ├── conformance/            # MoonLn vectors, language suite
│   ├── compile-fail/           # negative tests with expected codes
│   └── e2e/                    # project-level fixtures
├── fixtures/
│   ├── syntax/                 # .luna inputs
│   ├── ir/                     # golden LIR
│   └── moir/                   # golden byte images
└── xtask/
```

A single `tests/` tree at the workspace root is preferred over per-crate
`tests/` for cross-cutting suites; genuine unit tests stay inside their crate.

## 3.6 Workspace manifest sketch (proposal, not a file to create yet)

```toml
[workspace]
resolver = "2"
members = ["crates/*", "xtask"]

[workspace.package]
edition = "2021"
license = "Apache-2.0"
rust-version = "1.85"

[workspace.lints.rust]
unsafe_code = "forbid"
unused = "deny"

[workspace.lints.clippy]
all = "deny"
pedantic = "warn"

[profile.release]
lto = "thin"
codegen-units = 1
panic = "abort"
```

The exact toolchain version is a decision for the implementation phase; it must be
pinned, as MoonLn pins its own.

## 3.7 Alternatives considered

| Alternative | Verdict | Why |
| --- | --- | --- |
| Single crate with modules | Rejected for the long term | Cannot express "derivative depends only on the stable facade"; a module cannot be a versioned dependency. |
| Micro-crates per phase (`lunasc-lexer`, `lunasc-parser`, …) | Rejected | Each split adds a semver obligation and cross-crate inlining cost. The lexer and parser change together; they belong together. |
| `lunasc-types` as a separate crate now | Deferred | No proven need until a derivative wants LIR without the base type system. Named as the trigger for a future split. |
| A binary plugin ABI (C ABI for plugins) | Rejected for v1 | Enormous versioning and safety cost; Rust source-level traits are sufficient and can be stabilised later. See LSC-0004. |
| Depend on `moonln-core` for decoding/verification | Rejected | Couples releases and violates the runtime's ownership split; the published vectors are the contract. |
