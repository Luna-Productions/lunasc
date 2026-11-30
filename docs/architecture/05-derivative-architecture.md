# 5. Derivative-Language Architecture

## 5.1 The requirement

Luna Script is the standard language. Derivatives are independently specialised
languages that reuse selected parts of Luna's infrastructure. They must be able to
customise syntax, abstraction level, semantics, type-system extensions, memory
models, compiler behaviour, and ecosystem integrations — and they must **not** be
forced into Luna Script's abstraction level, type system, memory model, or object
model.

The architecture therefore cannot be "the Luna compiler plus flags". It must be a
set of infrastructure components with explicit seams, of which the Luna compiler is
one assembly.

## 5.2 Two kinds of code: neutral and Luna-specific

The single most important boundary in the whole design is this one.

| Category | Contains | Reusable by any derivative? |
| --- | --- | --- |
| **Abstraction-neutral infrastructure** | Spans, source manager, diagnostics, interning, deterministic containers, arenas, test harness, artifact writing, CLI scaffolding, manifest model | Yes, unconditionally |
| **Format infrastructure** | MoIR model, encoder/decoder, target-profile mechanism, conformance runner | Yes, if the derivative wants MoonLn integration |
| **Luna-specific policy** | Grammar, AST node kinds, name-resolution rules, type system, HIR lowering, semantic checks, LIR instruction semantics | Only if the derivative accepts Luna semantics |
| **Backend policy** | MoIR lowering, intrinsic selection, memory-layout decisions | Per derivative |

A derivative with a radically different language (say, a low-level language with
manual memory management, or a very high-level declarative language) can take the
first row, the second row if it wants MoonLn, and nothing else. It writes its own
frontend and its own IR.

This is the property that makes the architecture extensible without making it
complicated: the seams are at **infrastructure**, not at "every language rule is a
plugin".

## 5.3 Three integration modes

| Mode | What is reused | What is replaced | Cost | When to choose |
| --- | --- | --- | --- | --- |
| **M1 — Profile** | Everything | Nothing (configuration only) | Very low | Domain standard library, capability defaults, target constraints |
| **M2 — Dialect** | Everything except selected passes | Added/replaced parser rules, semantic passes, LIR passes | Medium | Same language family, extra syntax or checks, base subset preserved |
| **M3 — Independent language** | Infrastructure + optional MoIR adapter | Frontend, type system, IR, backend | High | Different abstraction level, different memory model, different type system |

These correspond to MoonLn's extension points E2, E5/E6, and "a separate language
that emits standard MoIR" `[VERIFIED docs/02-interop/derivative-language-architecture.md §3]`.
Note that E7 (runtime fork) remains unsupported on both sides.

### M1 — Profile

A profile changes *availability*, not semantics: which standard-library modules
exist, which capabilities are requested by default, which target constraints apply.
It requires no compiler code. It is a manifest plus a curated library set.

**Cost.** Near zero. **Risk.** None to the core, but a profile that changes
behaviour is mislabelled and must become a dialect.

### M2 — Dialect

A dialect adds or restricts syntax or semantics while preserving source
compatibility for the base subset. It uses the extension traits:

* `LexerConfig` (keyword/comment/literal forms);
* `Parser` (a replacement or wrapper parser);
* `SemanticPass` (additional checks or HIR rewrites);
* `LirPass` (additional optimization/validation);
* `DiagnosticContributor` (new codes in a reserved range).

**Cost.** Medium: the dialect must run the base conformance suite and its own, and
must track `lunasc-api` semver. **Risk.** Semantic divergence: a dialect that
silently changes base behaviour is a fork in disguise. The base subset suite is the
guard.

### M3 — Independent language

An independent language reuses only neutral infrastructure and, optionally, the
MoIR format layer. It owns its AST, its type system, and its IR. It reaches MoonLn
through a **MoIR adapter**: a translation from its IR to standard MoIR, validated by
the shared encoder and the published vectors.

**Cost.** High: it reimplements a frontend and a type system. **Benefit.** Complete
freedom of abstraction level and memory model. **Constraint.** If it claims Luna
compatibility, it must pass the base source-conformance suite; if it claims MoIR
compatibility, it must pass the runtime vectors; if it does neither, it is simply a
different language that happens to use the same infrastructure.

## 5.4 Does a derivative need Luna IR?

No. This is an explicit architectural decision.

| Approach | Gets base optimizations | Gets base diagnostics | Must translate | Coupling to LIR version |
| --- | --- | --- | --- | --- |
| Lower derivative AST to Luna IR | Yes | Yes | Own AST → LIR | Yes (internal) |
| Own IR → MoIR via adapter | No (its own passes) | Its own | Own IR → MoIR | No |
| Own IR → Luna IR → MoIR | Only if semantics match | Partly | Two translations | Yes |

**Recommendation.** A derivative should lower to Luna IR only if its semantics are
close enough that Luna's passes are valid. Otherwise it should own its IR and
implement a `MoIRBackend` that emits standard MoIR. Translating through Luna IR
"just to reuse the backend" is an anti-pattern when the semantics differ, because
every Luna pass then needs a proof that it is valid for the derivative.

This directly answers the brief's question: a derivative **can** have its own IR
and translate into a compatible representation when MoonLn integration is required.

## 5.5 The extension surface

The public surface is `lunasc-api`. It is deliberately **source-level Rust traits**,
not a binary plugin ABI. The trade-offs are in §5.7.

```text
trait Frontend {
    fn parse(&self, source: &SourceFile) -> ParseOutput;
    fn lower_to_hir(&self, ast: &Ast) -> HirModule;
}

trait TypeSystem {
    fn check(&self, hir: &mut HirModule, cx: &mut CheckContext) -> Result<(), ()>;
    fn type_of(&self, value: ValueId) -> TypeId;
}

trait SemanticPass {
    fn run(&self, hir: &mut HirModule, cx: &mut SemanticContext);
}

trait IrLowering {
    type Ir;
    fn lower(&self, hir: &HirModule) -> Self::Ir;
}

trait IrValidater {
    type Ir;
    fn validate(&self, ir: &Self::Ir) -> Result<(), Vec<IrError>>;
}

trait MoIRBackend {
    type Ir;
    fn emit(&self, ir: &Self::Ir, target: &TargetProfile)
        -> Result<Artifact, EmitError>;
}

trait DiagnosticContributor {
    fn codes(&self) -> &'static [DiagnosticCode];
}
```

Design notes:

* **Associated types**, not `dyn` everywhere, so a derivative can keep its own IR
  type without boxing every node. The driver assembles a concrete pipeline at
  startup.
* **Object safety is not required** for the IR traits; a `dyn` facade is provided
  only where runtime selection is needed (for example, a CLI selecting a dialect by
  name).
* **No trait exposes a private field.** The surface mentions only data types that
  are themselves public and semver-versioned.
* **Defaults are provided** for the base implementation, so a dialect that only
  wants one extra check implements one trait.

## 5.6 What a derivative cannot do

These are hard boundaries, not guidelines:

| Forbidden | Why |
| --- | --- |
| Emit a private MoIR opcode | Breaks the verifier contract; MoonLn rejects it |
| Require a patched runtime | It is a fork, not a derivative |
| Change base semantics inside a profile | Profiles configure availability, not meaning |
| Encode dialect behaviour in the runtime (`if dialect == …`) | Turns the runtime into a switchboard |
| Depend on `lunasc-semantics` internals | Every internal refactor becomes their breaking change |
| Claim "Luna Script" unqualified | Brand and trust; governance decision `[OPEN]` |

## 5.7 Trade-offs of the extension model

| Choice | Benefit | Cost | Alternative |
| --- | --- | --- | --- |
| Source-level Rust traits | Zero ABI risk, full type safety, inlining | Derivatives must be Rust and rebuild with the compiler | Stable C ABI plugins (rejected for v1: huge versioning/safety cost) |
| `lunasc-api` facade | Stable dependency for derivatives | One more crate and a curation burden | Depend on internal crates (rejected: no stability) |
| Associated types for IR | No boxing, no forced IR | Pipeline assembly is generic/monomorphised | `dyn` everywhere (simpler but slower and restrictive) |
| Luna IR optional | Freedom of abstraction level | No shared optimization for M3 | Mandatory Luna IR (rejected: forces one abstraction level) |
| No grammar hooks in base parser | Robust base grammar | Derivatives must own a parser for new syntax | Patching hooks (fragile, rejected initially) |

## 5.8 Compatibility and governance

The runtime already defines three conformance levels `[VERIFIED docs/02-interop/derivative-language-architecture.md §5]`.
The compiler architecture should use the same vocabulary rather than inventing a
second one:

| Level | Compiler-side evidence |
| --- | --- |
| **L1 — Compatible** | Base source suite passes; emits standard MoIR; runs on a stock MoonLn |
| **L2 — Extended** | L1 plus an extension suite and a declared manifest of additions |
| **L3 — Divergent** | Cannot claim Luna compatibility; must rename |

A derivative's CI should run the base suite against its compiler, not against Luna's
compiler, and publish the result. That is the mechanical test that keeps the family
coherent without a central approval process for every dialect.

## 5.9 Cost of forking versus extending

| Scenario | Fork the compiler | Use the extension surface |
| --- | --- | --- |
| Add one semantic check | Diverges forever; must port every upstream fix | One `SemanticPass` |
| Add syntax | Diverges the parser; upstream merges conflict | Own parser or a dialect parser |
| Different type system | Full fork | Replace `TypeSystem` |
| Different IR/abstraction | Full fork | M3 with own IR |
| Different backend | Fork the backend | Replace `MoIRBackend` / add a target profile |

The architecture makes the common cases cheap and the rare cases possible, which
is the correct ordering.

## 5.10 Summary

* Neutral infrastructure is the reuse unit; language rules are not.
* Three modes (profile, dialect, independent language) cover the realistic space.
* Luna IR is the standard interchange, **not** a mandatory layer.
* Derivatives can own their IR and translate to MoIR; that costs base
  optimizations but buys abstraction freedom.
* The extension surface is Rust source traits with semver, not a binary plugin ABI.
* Compatibility is proved by running the base suite, not by asking permission.
