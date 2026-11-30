# 10. Unresolved Decisions

Nothing in this list is decided by this proposal. Each item names the question, why
it matters to the architecture, the realistic options, who owns it, and whether it
blocks the first implementation step.

Priority labels:

* **P0** — blocks the first implementation step.
* **P1** — blocks the first usable milestone.
* **P2** — can be deferred past the first milestone, but must be decided before
  the feature it governs is built.

---

## 10.1 Language specification

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-01 | Is the language semicolon-terminated, newline-terminated, or both? | Determines lexer trivia policy, parser recovery, and formatter design | Explicit `;`, newline inference, optional `;` | Language owner | P0 |
| U-02 | Is `Function` a keyword with that exact casing? Are keywords case-sensitive? | Lexer keyword table and parser grammar | Fixed casing; case-insensitive keywords; contextual | Language owner | P0 |
| U-03 | Is `let` the only variable declaration form? Is `let` reassignable? | Parser and definite-assignment analysis | `let` immutable + `var`; `let` mutable; `let` with `mut` | Language owner | P0 |
| U-04 | How far does type inference go? | Type checker design; the confirmed rule is "report ambiguity, never guess" | Return-type only; local `let`; full bidirectional | Language owner | P0 |
| U-05 | What are the exact interpolation rules (`${…}` escaping, nested expressions, formatting)? | Desugaring and diagnostics | `${expr}` only; format specifiers; raw strings | Language owner | P1 |
| U-06 | Is `using` a namespace import, a module import, or both? | Distinguishes two AST nodes (2.6) | Namespace only; module only; overloaded by shape | Language owner | P0 |
| U-07 | What is the entry point contract? `main` returning `Int`, `Unit`, or a result type? | v0 can only return one `i64`; defines the first end-to-end test | `Int`; `Unit`; configurable | Language owner | P0 |
| U-08 | What is the comment and doc-comment syntax? | Lexer, formatter, documentation tooling | `//`, `/* */`, `///`, `/** */` | Language owner | P1 |
| U-09 | Is there a preprocessor, conditional compilation, or edition-gated syntax? | Parser and manifest | None; attributes; editions only | Language owner | P2 |
| U-10 | What is the identifier grammar (ASCII vs UAX #31)? | Lexer dependency and correctness | ASCII; Unicode UAX #31; Unicode with normalization | Language owner | P1 |

## 10.2 Type system and semantics

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-11 | Which type-system features exist: classes, structs, interfaces/traits, enums, generics, unions, nullable references? | Determines the HIR, the type checker, and the LIR type table | Minimal nominal core; full OO; trait-based | Language owner | P1 |
| U-12 | Is there inheritance? Single, multiple, or composition only? | Object model and method dispatch | Single; none; traits | Language owner | P1 |
| U-13 | Is nullability explicit (for example `String?`) or implicit? | Type checker and runtime representation | Explicit optional; implicit null; non-null by default | Language owner | P1 |
| U-14 | What are the integer widths and the default integer type? | Literal typing and lowering | `Int` = 64-bit; sized types; arbitrary precision | Language owner | P1 |
| U-15 | What is the default overflow behaviour: trap, checked error, wrapping, or saturating? | LIR policy field; MoonLn v0 traps | Trap; checked; wrapping; per-operation opt-in | Language owner | P1 |
| U-16 | What is the floating-point model and determinism policy? | LIR types and optimization rules | IEEE-754 strict; fast-math opt-in; fixed-point | Language owner | P2 |
| U-17 | What is the string model: UTF-8, UTF-16, indexing semantics, immutability? | Runtime representation and interop | Immutable UTF-8; UTF-16; byte strings | Language owner | P1 |
| U-18 | What is the error model: exceptions, result values, both? | LIR exception instructions; trap mapping | Exceptions; `Result`; hybrid | Language owner | P1 |
| U-19 | What is the concurrency model: async/await, threads, actors, structured concurrency? | HIR/LIR constructs and runtime scheduling | Async/await; threads; actors; none initially | Language owner | P2 |
| U-20 | Are generics monomorphised, erased, or reified? | Lowering and metadata | Monomorphise; erase; reify | Language owner | P2 |
| U-21 | Is there operator overloading? Conversion/coercion rules? | Type checker complexity | None; explicit traits; full | Language owner | P2 |
| U-22 | Is there pattern matching and exhaustiveness checking? | HIR and semantic analysis | Yes; no; limited | Language owner | P2 |

## 10.3 Memory and object model

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-23 | Is memory managed by a tracing GC, reference counting, ownership, or a hybrid? | LIR roots/safepoints; runtime cooperation | Tracing GC; RC; ownership; hybrid | Language owner with MoonLn (`O-03`/`O-04`) | P1 |
| U-24 | Is the object model classes-with-references, value types, or both? | LIR aggregates and layout | Classes only; structs + classes; value-first | Language owner | P1 |
| U-25 | Are closures first-class? How is the environment represented? | LIR call/aggregate design | First-class; function pointers only; none | Language owner | P1 |
| U-26 | Is there a borrow/aliasing discipline? | Type system and optimization freedom | None; full borrow checker; restricted | Language owner | P2 |
| U-27 | Is there deterministic destruction / RAII / `using`-style disposal? | LIR drop insertion and runtime hooks | Yes; no; opt-in | Language owner | P2 |

## 10.4 Runtime contract (joint with MoonLn)

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-28 | When will MoIR v1 exist, and what does it contain (types, calls, memory, control flow, imports)? | The entire usable backend depends on it | — | MoonLn owner + Luna owner | P1 |
| U-29 | Is MoIR typed or untyped at the boundary? | Lowering and verification design | Typed; untyped with descriptors; hybrid | Joint (`luna-script-bootstrap.md §8`) | P1 |
| U-30 | What is the intrinsic catalogue v0 (names, signatures, effects)? | `luna.print`, allocation, bounds checks, hashing | — | Luna proposes, MoonLn owns (ADR-0007) | P1 |
| U-31 | What is the module/container format (manifest, imports, debug info)? | Sidecar vs embedded metadata; ADR-0005 | — | MoonLn (ADR-0005, no file today) | P1 |
| U-32 | What is the capability declaration format, and what is denied by default? | `luna.print` and all host I/O | — | MoonLn (ADR-0006) | P1 |
| U-33 | How are structured values marshalled across the ABI? | Host calls with strings/records | Handles; serialised; typed descriptors | Joint | P2 |
| U-34 | What is the source-map/debug-info format? | Sidecar schema and eventual embedding | Sidecar now; DWARF later; custom section | Joint | P1 |
| U-35 | Is textual MoIR normative or a debugging aid? | Tooling and test fixtures | Binary normative; text normative; text aid | MoonLn (`moir-v0.md`) | P2 |

## 10.5 Compiler architecture

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-36 | Is LIR internal or a public, stable contract? | Optimization freedom vs derivative stability | Internal; public stable; public unstable | Luna owner | P0 (for LSC-0001) |
| U-37 | Is incremental compilation in scope for v1? | Source manager, node IDs, cache design | No; module-level; fine-grained | Luna owner | P2 |
| U-38 | Is an LSP/IDE a first-class deliverable from the start? | CST choice, node stability, error recovery quality | Yes; later; separate project | Luna owner | P1 |
| U-39 | Is a reference interpreter part of this repository? | Differential testing oracle | Yes; separate project; both | Luna owner | P1 |
| U-40 | What is the minimum supported Rust version and toolchain policy? | Reproducible builds and dependency choices | Pinned stable; latest stable; MSRV policy | Luna owner | P0 |
| U-41 | Are third-party crates allowed beyond Unicode identifiers? | Supply chain and auditability | std-only; allow-list; open | Luna owner | P0 |
| U-42 | Is `unsafe` ever permitted in compiler crates? | Safety policy and Miri requirements | Never; ADR + SAFETY; allowed | Luna owner | P0 |
| U-43 | What is the edition policy (how syntax/semantics evolve)? | Manifest and compatibility | C#-style editions; semantic versioning; none | Luna owner | P1 |
| U-44 | Is the standard library in this repository or separate? | Build graph and release cadence | Separate; monorepo; both | Luna owner | P1 |
| U-45 | What is the package/module naming and registry model? | Manifest, imports, reproducibility | Moon Tool registry; Git-based; local only | Luna owner + Moon Tool | P2 |

## 10.6 Derivatives and ecosystem

| ID | Question | Why it matters | Options | Owner | Priority |
| --- | --- | --- | --- | --- | --- |
| U-46 | May a dialect add syntax, or only restrict and annotate the base? | Parser extension surface (`O-14`) | Add; restrict only; both with levels | Luna owner | P1 |
| U-47 | Is the derivative registry centralised or a static list? | Governance and CI (`O-13`) | Central; Git-hosted list | Luna owner | P2 |
| U-48 | What is the naming/trademark policy for derivatives? | Brand and trust (`O-12`) | Qualified names required; permissive | Luna owner | P2 |
| U-49 | Is the AppMoon contract schema and resolver protocol defined by AppMoon or jointly? | Boundary stability | AppMoon owns; joint; compiler owns | AppMoon + Luna | P2 |
| U-50 | Does the initial compiler need any AppMoon functionality? | Whether AppMoon is a dependency | No (this proposal); yes | Luna owner | P1 |

## 10.7 Decisions needed before implementation starts

The first implementation step (a skeleton that compiles the smallest arithmetic
subset to a v0 image) needs only these:

| ID | Decision |
| --- | --- |
| U-01, U-02, U-03 | Basic lexical and declaration grammar for the subset |
| U-06 | Whether `using` is in the subset at all (recommended: not initially) |
| U-07 | Entry-point shape for the first end-to-end test |
| U-36 | LIR internal (recommended) |
| U-40, U-41, U-42 | Toolchain, dependency, and `unsafe` policy |
| LSC-0001 … LSC-0008 | Acceptance or amendment of the proposed architecture decisions |

Everything else can be decided later without invalidating the skeleton, provided
the architecture keeps the seams described in this proposal.

## 10.8 What this proposal deliberately does not decide

| Not decided here | Where it belongs |
| --- | --- |
| The grammar | Language specification |
| Type-system feature set | Language specification |
| Memory model | Language specification with MoonLn |
| MoIR v1 contents | MoonLn |
| Intrinsic semantics | MoonLn, with Luna proposals |
| AppMoon contract schema | AppMoon |
| Derivative naming policy | Luna governance |

This separation is itself an architectural decision: the compiler must not become
the place where unresolved language questions are answered by accident.
