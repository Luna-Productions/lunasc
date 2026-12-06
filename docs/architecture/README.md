# Luna Script — Compiler Architecture Proposal

| Field | Value |
| --- | --- |
| Status | **Proposal. Not approved. No implementation exists.** |
| Scope | Internal compiler architecture and interfaces for Luna Script |
| Audience | Luna Script project owner, compiler engineers, derivative-language authors |
| Runtime evidence | `Luna-Productions/MoonLn-Runtime` at commit `38bb240`, inspected read-only |
| Supersedes | Nothing |

This directory is the architecture baseline for the Luna Script compiler. It is
deliberately a **design document set**, not a repository skeleton and not an
implementation. Nothing here creates a Cargo project, a grammar, or a MoIR
extension.

## Reading order

| # | Document | Answers |
| --- | --- | --- |
| 1 | [Architecture overview](01-architecture-overview.md) | What is the pipeline, what are its stages, what are the invariants? |
| 2 | [Subsystem specifications](02-subsystems.md) | For each of the 16 subsystems: responsibility, inputs, outputs, boundaries, dependencies, independence, future work |
| 3 | [Rust workspace proposal](03-rust-workspace.md) | Which crates, why, with which dependencies and tests |
| 4 | [IR strategy](04-ir-strategy.md) | Is Luna IR necessary? How does it relate to AST and MoIR? |
| 5 | [Derivative architecture](05-derivative-architecture.md) | How specialised languages reuse infrastructure without sharing every rule |
| 6 | [MoonLn integration](06-moonln-integration.md) | What is verified today, what is planned, what the backend may and may not assume |
| 7 | [AppMoon boundary](07-appmoon-boundary.md) | How external ecosystems integrate later without coupling the compiler |
| 8 | [Testing strategy](08-testing-strategy.md) | Unit, integration, conformance, negative, regression, backend compatibility |
| 9 | [ADR drafts](09-adr-drafts.md) | Eight proposed decisions, each with alternatives and consequences |
| 10 | [Unresolved decisions](10-unresolved-decisions.md) | What only the language owner can decide |

## Labels used in this proposal

| Label | Meaning |
| --- | --- |
| `[VERIFIED]` | Confirmed against MoonLn repository files at commit `38bb240`; path cited. |
| `[PROPOSED]` | This proposal's recommendation. Reversible until its ADR is accepted. |
| `[OPEN]` | Undecided; requires the project owner. |
| `[GAP]` | Something the architecture needs but that does not exist yet, on either side. |
| `[DERIVED]` | A consequence of a confirmed requirement or a verified fact. |

## One-paragraph summary

Luna Script compiles through a layered pipeline: a lossless syntax tree, a typed
semantic model, one target-independent SSA/CFG intermediate representation
(**Luna IR**), and a profile-gated MoIR backend. The compiler is a Rust workspace
of a small number of crates with enforced dependency direction. MoonLn is treated
as an **external, versioned contract**, not as a linked library: the compiler emits
MoIR bytes and validates itself against MoonLn's published conformance vectors. The
MoIR that exists today (v0) is an eight-opcode, `i64`-only stack format with no
calls, memory, aggregates, imports, or control flow, so **no realistic Luna Script
program can be compiled to it yet**; the backend is therefore designed around a
target-profile abstraction that refuses to emit anything the target cannot express.
Derivatives may replace the frontend, the type system, the IR, or the backend, and
may own their own IR as long as they translate to standard MoIR when MoonLn
compatibility is claimed. AppMoon ecosystem negotiation is kept out of the compiler
core and materialised into pinned, reproducible artifacts by external tooling.

## Evidence boundary

The project brief said the MoonLn repository was available in the project's `md`
directory. **No such directory exists in this workspace.** At the time of writing,
the repository contains only `README.md` and `LICENSE`. The findings in
[06-moonln-integration.md](06-moonln-integration.md) therefore come from a
read-only clone of the upstream repository at commit `38bb240`
(`docs(maturity): record the sanitizer and mutation evidence, including TSan`,
2026-11-30). The MoonLn repository was not modified.
