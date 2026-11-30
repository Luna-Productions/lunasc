# 9. Architecture Decision Records — Drafts

All eight records below are **Proposed**. None is accepted. This document does not
approve them on the project owner's behalf, and the architecture must not be
implemented as if they were accepted.

Numbering is `LSC-####` to avoid colliding with MoonLn's `ADR-####` series. When a
record is accepted it should be split into its own file, frozen, and superseded
rather than edited.

---

## LSC-0001 — Layered pipeline with one Luna IR

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0007, MoonLn MoIR v0 |

### Context

The AST is untyped and tree-shaped. MoIR v0 is an `i64`-only stack format with no
control flow, calls, memory, or aggregates `[VERIFIED docs/02-interop/moir-v0.md §8]`.
Neither can serve as the place where validation, optimization, and lowering happen.
The alternative is a chain of IRs (HIR, MIR, LIR), which is the shape used by large
compilers but adds layers before there is evidence each is needed.

### Decision

Use exactly two representations after parsing:

1. a **typed HIR** that is the semantic model (no separate IR crate);
2. **Luna IR (LIR)**, a typed SSA/CFG representation with source spans, explicit
   effects, and explicit policy fields (overflow, bounds, initialization).

Pipeline: source → CST/AST → name resolution → typed HIR → LIR → validate →
optimize → target lowering → MoIR.

### Alternatives

| Alternative | Why not |
| --- | --- |
| AST → MoIR directly | No optimization, no target-neutral validation, diagnostics in stack terms, no derivative reuse |
| Four or more IR layers now | Each layer must earn its keep; no transformation yet requires one |
| Reuse a third-party IR framework | Adds a large dependency and a semantics mismatch; control over spans and policy is essential |

### Consequences

**Positive.** One place to validate and optimize; one interchange format for
derivatives; clear separation of semantics from encoding.

**Negative.** LIR is another schema to version and document; building it is real
work before the first program runs.

**Risks.** LIR could accrete target-specific fields. Mitigation: the validator and
the crate boundary forbid MoIR concepts in `lunasc-ir`.

### Validation

* A derivative can reuse LIR without importing the base parser.
* LIR textual round-trip is stable.
* Every LIR instruction carries a span.

### Owner decision required

Accept, reject, or amend the two-representation rule and the single-IR choice.

---

## LSC-0002 — MoIR emission is target-profile gated; never invent capabilities

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner, with MoonLn review |
| Related | LSC-0008, MoonLn `moir-v0.md`, `luna-script-integration.md` |

### Context

The compiler must produce MoIR MoonLn accepts. MoonLn's verifier is the arbiter,
and MoIR v0 supports only eight opcodes over `i64`. Future MoIR versions, the
intrinsic catalogue (ADR-0007), and the container format (ADR-0005) are documented
as not existing. A compiler that guesses at them will emit images the runtime
rejects, or worse, images with undefined meaning.

### Decision

1. Model the target as data: `TargetProfile` with MoIR version, limits, supported
   instructions, supported types, calls/memory/control-flow flags, intrinsic set,
   ABI hash, and capability schema.
2. Run a **legality check** before emission. Any construct the profile cannot
   express produces a diagnostic naming the construct and the limitation; no bytes
   are written.
3. Emit only constructs present in the published specification and the profile.
4. Never link `moonln-core`; test against the published conformance vectors and,
   in CI, the real runtime.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Emit a best-effort image | The verifier rejects it; worse, a future runtime might accept it with different meaning |
| Wait for MoIR v1 before writing a backend | Forfeits the ability to validate the pipeline and the arithmetic semantics today |
| Link the runtime's decoder/verifier | Couples releases; contradicts MoonLn's ownership split |

### Consequences

**Positive.** The compiler is honest about the target; a new MoIR version is a new
profile and emitter, not a frontend rewrite; failures are early and clear.

**Negative.** The usable feature set is tiny until MoIR v1 exists.

**Risks.** A profile can drift from the specification. Mitigation: profiles are
generated from the spec document where possible and tested against the vectors.

### Validation

* Every emitted fixture passes `moonln verify`.
* Unsupported programs fail with `LS5xxx`, not with a runtime rejection.
* The v0 profile's instruction set equals the published table exactly.

### Owner decision required

Accept the profile gate and the refusal to emit unsupported constructs.

---

## LSC-0003 — Workspace shape and dependency rules

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0004, LSC-0007 |

### Context

A single crate is simpler but cannot express "a derivative depends only on a
stable facade". Micro-crates add semver obligations and inlining costs without
enforcing a real boundary.

### Decision

A workspace of seven library crates plus two dev-only crates:

`lunasc-base`, `lunasc-syntax`, `lunasc-semantics`, `lunasc-ir`, `lunasc-moir`,
`lunasc-api`, `lunasc-driver`, `lunasc-testkit` (dev), `xtask` (dev).

Rules:

* dependency direction is strictly downward (see the graph in
  [03-rust-workspace.md](03-rust-workspace.md));
* `lunasc-base` is abstraction-neutral and contains no Luna-specific concept;
* `lunasc-api` is the only crate derivatives depend on;
* `xtask` enforces the rules in CI;
* a new crate requires an ADR and a named boundary.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Single crate | Cannot provide a stable derivative dependency; no compile-time boundary enforcement |
| Micro-crates per compiler phase | Semver and inlining cost without a boundary |
| Separate `lunasc-types` crate now | No proven need; named as the trigger for a future split |

### Consequences

**Positive.** Boundaries are enforced by the compiler; derivatives have a stable
surface; MoIR changes are isolated.

**Negative.** More manifests and a slightly slower first build.

### Validation

* `xtask` fails on a forbidden dependency edge.
* The extension-surface contract crate compiles against `lunasc-api` alone.

### Owner decision required

Accept the crate set and the rule that new crates require an ADR.

---

## LSC-0004 — Extension model: source-level Rust traits, no binary plugin ABI in v1

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0003, LSC-0007 |

### Context

Derivatives must customise the compiler without forking it. The options are a
stable binary plugin ABI (C ABI) or source-level Rust traits compiled into the
compiler.

### Decision

Use source-level Rust traits in `lunasc-api`, versioned by semver. Do not ship a
stable binary plugin ABI in the first version. Keep the door open by defining
traits with associated types and a narrow data surface.

### Alternatives

| Alternative | Why not now |
| --- | --- |
| C ABI plugin system | Enormous versioning, safety, and marshalling cost; no demonstrated need |
| Scripting-language plugins | Contradicts the Rust-only implementation constraint and adds a runtime dependency |
| No extension surface; forks only | Contradicts the derivative requirement |

### Consequences

**Positive.** Type safety, inlining, no ABI risk. A derivative is a Rust crate that
pins a compiler version.

**Negative.** Non-Rust authors cannot write plugins; a derivative must rebuild with
the compiler.

**Risks.** The trait surface can become too broad. Mitigation: a contract-test crate
that implements every trait minimally, and a rule that no trait exposes a private
field.

### Validation

* The contract-test crate builds on every change.
* A sample dialect implements one pass without touching shared crates.

### Owner decision required

Accept source-level traits as the v1 extension model.

---

## LSC-0005 — The compiler core performs no network I/O

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0002, AppMoon boundary, MoonLn offline resolution |

### Context

AppMoon integration implies contacting external ecosystems. MoonLn's loader is
explicitly offline: it receives a resolved set with content hashes, and fetching
and version solving belong to tooling `[VERIFIED docs/01-architecture/architecture-specification.md §9.3]`.
Reproducible builds are a stated quality goal.

### Decision

1. The compiler core performs no network access, ever, including behind a flag.
2. External integration directives are resolved by an external tool into pinned
   artifacts (generated source, contract manifest, lockfile entries).
3. The compiler consumes only materialised artifacts as ordinary source.
4. The default `ExternalModuleProvider` refuses and emits a diagnostic; it never
   silently ignores a directive.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Resolve integrations inside the compiler | Non-reproducible, larger attack surface, hides developer choices |
| Allow network behind an opt-in flag | Still breaks determinism and creates two build modes |

### Consequences

**Positive.** Offline builds, reproducibility, a smaller attack surface, and
enforceable "no silent replacement".

**Negative.** An extra tool and a two-step workflow.

### Validation

* The compiler binary has no network dependency (dependency audit).
* A build from a warm cache and lockfile works offline.
* A directive without a resolver fails with a clear diagnostic.

### Owner decision required

Accept the no-network rule and the external-resolver boundary.

---

## LSC-0006 — Diagnostics are a stable, machine-readable API

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0001, testing strategy |

### Context

Tooling (IDE, CI, editor integrations) must consume errors without scraping prose.
MoonLn treats status codes as a frozen interface; the compiler should treat
diagnostic codes the same way.

### Decision

1. Every diagnostic has a stable code (`LS####`), a severity, a primary span, and
   zero or more labels.
2. Message wording is **not** part of the contract; the code is.
3. Rendering is owned by the driver; stages never print.
4. Machine-readable output (JSON, later SARIF) is a supported interface.
5. Every code has at least one compile-fail test.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Free-form messages only | Tooling breaks on every wording change |
| Codes assigned per module | Collisions and no stable external reference |

### Consequences

**Positive.** Stable tooling, precise tests, a published catalogue.

**Negative.** Codes must be allocated deliberately; retiring one requires a
deprecation note.

### Validation

* 100% of codes have a negative test.
* JSON output round-trips through a schema test.

### Owner decision required

Accept codes as the stable contract.

---

## LSC-0007 — Derivatives may own their IR; Luna IR is the standard, not mandatory

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner |
| Related | LSC-0001, LSC-0004, MoonLn derivative architecture |

### Context

Derivatives may have different abstraction levels, type systems, and memory
models. Forcing them through Luna IR would either break their semantics or require
every Luna optimization to be re-proved for them.

### Decision

1. Luna IR is the standard interchange for languages that share Luna semantics.
2. A derivative may define its own IR and implement a `MoIRBackend` that emits
   standard MoIR.
3. A derivative that claims Luna compatibility must pass the base source-conformance
   suite; one that claims MoIR compatibility must pass the runtime vectors.
4. Translation through Luna IR "to reuse the backend" is an anti-pattern when
   semantics differ.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Mandatory Luna IR | Forces one abstraction level, contradicting the requirement |
| No shared IR at all | Forfeits shared validation and optimization for compatible languages |

### Consequences

**Positive.** Freedom of abstraction; a clear compatibility test.

**Negative.** Independent derivatives lose base optimizations and must maintain
their own IR.

### Validation

* A minimal M3 example emits a valid v0 image without importing `lunasc-ir`'s
  builder (only the MoIR encoder).

### Owner decision required

Accept the optional-IR rule and the compatibility claims.

---

## LSC-0008 — Source maps as a sidecar until MoonLn defines a container

| Field | Value |
| --- | --- |
| Status | **Proposed** |
| Date | 2026-11-30 |
| Deciders | Luna Script project owner, with MoonLn review |
| Related | LSC-0002, MoonLn `moir-v0.md`, `luna-script-bootstrap.md` |

### Context

The integration contract promises a source map (IR offset → file/line/column)
`[VERIFIED docs/02-interop/luna-script-integration.md §3]`, but MoIR v0 has no
section table and no debug field
`[VERIFIED docs/02-interop/moir-v0.md §2]`. ADR-0005, which owns the module
format, has no file in the MoonLn repository.

### Decision

1. Do not invent a MoIR section, header field, or debug encoding.
2. Emit a **sidecar** source-map artifact alongside the v0 image, with a versioned
   schema owned by Luna Script.
3. Record in the sidecar that it is provisional and not part of the MoIR contract.
4. When MoonLn publishes a container/debug format, adopt it and retire the sidecar
   through a deprecation window.

### Alternatives

| Alternative | Why not |
| --- | --- |
| Append a custom section to the image | The decoder rejects trailing bytes; it would not load |
| Encode locations in instruction selection | Cannot express file/line/column; pollutes semantics |
| Wait for ADR-0005 and ship without maps | Acceptable, but loses usability work that can start now |

### Consequences

**Positive.** Debuggability can be built without violating the format; the sidecar
is easy to replace.

**Negative.** A second artifact to distribute; not available to a bare runtime.

### Validation

* The sidecar schema is versioned and validated.
* A future container format can carry the same data without changing LIR.

### Owner decision required

Accept the sidecar as a provisional artifact and the joint ADR with MoonLn.
