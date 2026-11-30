# 2. Subsystem Specifications

Each subsystem is specified with the same seven questions: responsibility,
inputs, outputs, boundaries, dependencies, what must remain independent, and which
future extensions it must accommodate. The crate that owns each subsystem is named
in [03-rust-workspace.md](03-rust-workspace.md).

A recurring rule: **a subsystem may expose data to later stages, but may not import
a later stage to ask it a question.** When a later stage needs earlier information,
the earlier stage publishes it as a side table.

---

## 2.1 Source management

**Responsibility.** Own the bytes of every input and the identity of every location.
Load files (or virtual buffers), validate encoding, assign `FileId`s, and provide
`Span` and line/column mapping.

**Inputs.** Filesystem paths, in-memory buffers, or a virtual file system supplied
by the driver.

**Outputs.** `SourceFile { id, path, text }`, `Span`, `LineIndex`, and
`SourceManager` queries (`span_text`, `line_col`, `location`).

**Boundaries.** Does not tokenize, does not know syntax, does not decide what a
file means. Does not read environment variables or network resources.

**Dependencies.** None beyond `std` (and a Unicode segmentation helper if column
mapping supports grapheme boundaries).

**Must remain independent.** Of the parser, the type system, and the diagnostics
renderer. Diagnostics *carry* spans; they do not require the source manager to
render.

**Future extensions.** Incremental re-loading (file content hash → reuse), virtual
files for generated code and AppMoon materialisations, and alternate column modes
(byte / UTF-8 scalar / UTF-16) for IDE and interop consumers. None of these change
the `Span` representation.

**Notes.** Byte offsets are the canonical unit. UTF-16 columns exist only because
some host ecosystems count in UTF-16; the compiler must not adopt UTF-16 internally.

---

## 2.2 Lexer

**Responsibility.** Convert source text into a token stream with exact spans,
preserving trivia (whitespace, comments, newlines) for tooling and for lossless
round-tripping.

**Inputs.** `SourceFile`.

**Outputs.** A `Token` sequence, each with `TokenKind`, `Span`, and trivia
attachment policy. On invalid input: an `Unknown` token plus a diagnostic.

**Boundaries.** Does not decide whether a token is a keyword in context if the
language uses contextual keywords; it produces a *word* token and the parser
classifies it. Does not build syntax nodes. Does not resolve escapes into values
beyond what the token needs (the parser or a literal evaluator does that).

**Dependencies.** Source management, diagnostics.

**Must remain independent.** Of names, types, and MoIR. The lexer must not know the
standard library.

**Future extensions.** A `Lexicon` configuration (keyword set, comment forms,
string forms) so a derivative can reuse the scanner without forking it, and an
incremental mode keyed by edit ranges. Derivatives with fundamentally different
lexical structure (significant indentation, raw text blocks) may provide their own
lexer; the shared `SourceManager` and diagnostic sink still apply.

**Open point.** Identifier grammar is `[OPEN]`: ASCII-only initially, or UAX #31
Unicode identifiers. This is a language-spec decision, not a compiler one, but it
determines whether the lexer needs a Unicode identifier dependency.

---

## 2.3 Parser

**Responsibility.** Build a lossless concrete syntax tree (CST) and a typed AST
facade, with error recovery that keeps going after a syntax error.

**Inputs.** Token stream.

**Outputs.** `Cst` (all tokens, including trivia), `Ast` (typed node views with
stable `NodeId`s), and a list of syntax diagnostics. A parse always produces a tree,
even when it produces errors.

**Boundaries.** Does not resolve names, does not type-check, does not evaluate
constants. It recognizes *shape*, not *meaning*. It does not decide whether
`using moonLn.web = { … }` is legal; it parses the shape and the semantic layer
decides.

**Dependencies.** Lexer, source management, diagnostics.

**Must remain independent.** Of symbol tables and types. A parser that needs to
know a type to parse is a design defect (the classic "lexer hack").

**Future extensions.** A `Parser` trait so a dialect can supply its own grammar;
recovery strategy configuration per construct; and a stable node-id scheme for
incremental parsing and IDE tooling. Grammar *extension hooks* inside the base
parser are explicitly **not** recommended initially: patching a hand-written
recursive-descent parser from outside is fragile. A derivative that needs new
syntax should own its parser and reuse the rest.

**Error recovery.** Panic-mode with synchronization sets (statement boundaries,
closing braces, declaration keywords). Recovery must never loop without consuming a
token. A hard cap on cascaded diagnostics per construct prevents error storms.

---

## 2.4 AST

**Responsibility.** Provide the untyped, lossless syntactic model that every later
stage consumes.

**Inputs.** Produced by the parser.

**Outputs.** Node types for declarations, statements, expressions, patterns,
types-as-written, and directives (including integration directives). Every node has
a `NodeId` and a `Span`.

**Boundaries.** The AST is **untyped**: it contains `TypeRef` (syntax) but never a
resolved `Type`. It contains `NameRef` (syntax) but never a resolved symbol. It is
immutable once built.

**Dependencies.** Source management only.

**Must remain independent.** Of semantic information. Keeping the AST untyped is
what allows the same tree to be re-analyzed under different type systems (a
derivative case) without reparsing.

**Future extensions.** Node kinds for syntax the base language does not have yet
(patterns, effects, compile-time constructs), added behind a syntax-version gate so
old trees remain interpretable. Stable node IDs also support formatters and LSP.

**Trade-off recorded.** A lossless CST costs memory versus a "throwaway" AST. It is
chosen because ecosystem productivity is a primary goal: formatting, IDE features,
and precise diagnostics all require trivia and exact spans, and reconstructing them
from a lossy AST is not possible.

---

## 2.5 Name resolution

**Responsibility.** Turn syntactic names into resolved references to declarations,
and report unknown, ambiguous, or duplicate names.

**Inputs.** AST plus the module graph (from 2.6).

**Outputs.** A resolved AST (or a resolution side table keyed by `NodeId`), symbol
tables per scope, and `DefId`s for every declaration.

**Boundaries.** Does not compute types. Does not decide overload resolution by type
(that is type checking). Does not emit code.

**Dependencies.** AST, module graph, diagnostics.

**Must remain independent.** Of the type checker. Resolution may need to know
*that* a declaration exists and its kind, not its type.

**Algorithm.** Two phases: (1) collect declarations in each scope, detecting
duplicates; (2) resolve references in bodies. This makes forward references legal
and keeps error messages stable regardless of declaration order.

**Future extensions.** Configurable lookup policies per profile/dialect (for
example, whether `using` imports are transitive), and support for generated
declarations from external integrations. The resolution algorithm is a policy
object, not hard-coded rules scattered through the code.

---

## 2.6 Namespace and import resolution

**Responsibility.** Resolve `namespace` declarations, `using` directives, and
module imports into a deterministic module graph.

**Inputs.** AST namespace/import declarations, project manifest, and a module
locator (filesystem or virtual).

**Outputs.** `ModuleGraph` with content-addressed module identities, resolved
import edges, and diagnostics for missing, cyclic, or ambiguous imports.

**Boundaries.** Namespaces are **organizational and lexical**; imports move
symbols **across modules**; package resolution is a **build-level** concern owned
by the driver and Moon Tool. This subsystem does not download packages and does not
solve versions.

**Dependencies.** AST, source management, manifest model, diagnostics.

**Must remain independent.** Of the type system. Import resolution must work for a
module whose types are not yet checked.

**Future extensions.** Derivative module systems, generated modules, and external
integration namespaces (AppMoon) that appear as ordinary resolved modules after
materialisation. Content hashes, not version ranges, are the identity, matching
MoonLn's offline-resolution stance.

**Open point.** The established snippet `using moonLn` and the proposed
`using moonLn.web = { … }` have different shapes. Whether the former is a namespace
import and the latter a directive is `[OPEN]`; the architecture models both as
distinct AST nodes so the grammar can be settled without re-architecting.

---

## 2.7 Semantic analysis

**Responsibility.** Establish meaning: build the typed HIR, desugar surface
constructs, enforce language rules that are not type rules (definite assignment,
mutability, reachability, exhaustiveness), and evaluate compile-time constants.

**Inputs.** Resolved AST.

**Outputs.** Typed HIR plus side tables: `TypeTable`, `DefTable`, `ConstTable`,
and semantic diagnostics.

**Boundaries.** Does not emit LIR or MoIR. Does not perform target-specific
lowering (for example, deciding how overflow is checked). Does not choose memory
layout.

**Dependencies.** Name resolution, type system, diagnostics.

**Must remain independent.** Of the backend and of MoonLn. Semantic analysis must
be able to run in a "check only" mode with no target selected.

**Future extensions.** A registry of semantic passes so a dialect can add checks
without editing the base. Explicit extension points for new statement/expression
forms, each with a HIR lowering.

**Desugaring policy.** Surface sugar is lowered *here*, not in the backend, so
every backend sees one canonical form. Examples: string interpolation becomes an
explicit formatting operation; `for` becomes a loop protocol; compound assignment
becomes read-modify-write. Each desugaring must preserve spans so diagnostics still
point at the user's code.

---

## 2.8 Type checking and inference

**Responsibility.** Assign types, check compatibility, resolve overloads, and infer
types where the language permits — reporting ambiguity rather than guessing.

**Inputs.** HIR declarations and expressions, plus the type-system configuration.

**Outputs.** Fully typed HIR (every expression has a `TypeId`), a coercion table,
and type diagnostics.

**Boundaries.** Does not decide runtime representation. Does not lower to IR. Does
not perform monomorphisation unless the type-system implementation chooses to as an
internal step (the runtime explicitly does not instantiate generics).

**Dependencies.** Name resolution, AST type syntax, diagnostics.

**Must remain independent.** Of the backend and of MoIR's value model. The type
system talks in language types, not in `i64`/pointer categories.

**Recommended strategy.** Bidirectional type checking with local inference and
unification for generic parameters. Explicit variable types (a confirmed language
direction) keep inference local and predictable. Function return-type inference is
allowed only where a single unambiguous type can be derived; otherwise a diagnostic
states the ambiguity and the candidate types.

**Future extensions.** A `TypeSystem` trait so a derivative can replace or extend
the type system (for example, adding linear or effect types) without forking the
semantic layer. The base implementation is one implementation of that trait, not a
privileged core.

**Hard rule.** Inference never silently widens, never guesses a numeric type, and
never resolves an ambiguous overload by declaration order. Ambiguity is an error.

---

## 2.9 Diagnostics and error recovery

**Responsibility.** Provide one diagnostic model, stable codes, and a rendering
pipeline; coordinate recovery so a single compile reports many independent errors.

**Inputs.** Diagnostics emitted by any stage; source manager for rendering.

**Outputs.** Human text, JSON, or SARIF; a non-zero exit status when any error is
present. Machine-readable output is a stable contract.

**Boundaries.** Stages create diagnostics; they do not print. Rendering is owned by
the driver. Diagnostic *codes* are stable; message *wording* is not part of the
contract.

**Dependencies.** Source management (for spans and snippets).

**Must remain independent.** Of every analysis stage. Adding a diagnostic must not
require changing the renderer.

**Future extensions.** Localisation, fix-its consumed by an IDE, a published
diagnostic catalogue generated from the code, and suppression controls with explicit
justification. Codes are namespaced by area (`LS1xxx` syntax, `LS2xxx` names,
`LS3xxx` types, `LS4xxx` IR, `LS5xxx` target/emission, `LS9xxx` internal).

**Recovery policy.** Each stage declares which errors are recoverable. A stage that
cannot continue (for example, a malformed manifest) stops that unit and reports one
error, rather than cascading. Duplicate diagnostics at the same span with the same
code are merged.

---

## 2.10 Luna IR

**Responsibility.** Represent a program in a target-independent, typed, SSA form
over a control-flow graph — the form in which validation, optimization, and
lowering happen.

**Inputs.** Typed HIR.

**Outputs.** `LirModule`: functions, basic blocks, SSA values, instructions,
terminators, type table, source spans, and effect/safepoint annotations.

**Boundaries.** Does **not** encode MoIR opcodes, MoonLn ABI details, intrinsic
numbers, or target register/stack decisions. Does not contain syntax sugar. Does
not contain unresolved names.

**Dependencies.** Type system (types as opaque `TypeId`s), source spans.

**Must remain independent.** Of the backend. The same LIR must be lowerable to a
future MoIR version, to a derivative backend, or to a reference interpreter.

**Future extensions.** New instruction families (aggregates, closures, exceptions,
async), each introduced behind an LIR version so tooling can reason about
compatibility. A textual LIR form for tests and debugging.

**Design constraint.** LIR is a *semantic* IR: it says "add these two integers with
the language's overflow semantics", not "emit `add`". Choosing whether that becomes
a checked add, a wrapping add, or a trap is a lowering decision made with the
target profile in hand.

---

## 2.11 IR validation

**Responsibility.** Independently verify that a constructed or transformed
`LirModule` satisfies all IR invariants, before any optimization or emission.

**Inputs.** `LirModule`.

**Outputs.** `Ok(())` or structured errors with IR locations and, where possible,
source spans.

**Boundaries.** Validation does not repair. It does not optimize. It does not know
the target. It is a pure function of the module.

**Dependencies.** LIR data model only.

**Must remain independent.** Of construction. The validator must be written against
the specification, not against the builder's assumptions — otherwise it validates
the builder's bugs.

**Rules (initial).** Every block ends in exactly one terminator; every SSA use is
dominated by its definition; every value has exactly one definition; types are
well-formed; calls match declared signatures; effects are declared; every
instruction has a span; the entry block exists and is unique; no unreachable block
is reachable from an export without being marked.

**Future extensions.** Target-specific validation is **not** added here; it belongs
to the backend's target profile. Keeping the LIR validator target-neutral is what
lets derivatives reuse it.

---

## 2.12 MoIR lowering and generation

**Responsibility.** Translate validated LIR into a MoIR module image that the
declared target can actually verify and run.

**Inputs.** Validated, optimized LIR plus a `TargetProfile`.

**Outputs.** Module image bytes, a manifest (when a container format exists), a
source-map sidecar, and emission diagnostics.

**Boundaries.** This is the only subsystem allowed to know MoIR encoding. It must
not change language semantics to fit the target; if the target cannot express a
construct, it emits a diagnostic and refuses.

**Dependencies.** LIR, MoIR format model, target profile, diagnostics.

**Must remain independent.** Of parsing, name resolution, and type inference. It
consumes only LIR.

**Future extensions.** A `MoIRVersion` abstraction with one emitter per supported
version. Today only v0 exists, and it can express a single `i64` expression.
Adding v1 (types, calls, memory, control flow) must not require changing LIR; it
requires a new emitter and a new target profile.

**Hard rule.** No opcode, intrinsic, ABI call, or container field is emitted unless
it appears in the published MoIR specification and in the target profile. This is
invariant I-2 and the subject of ADR LSC-0002.

---

## 2.13 Runtime integration

**Responsibility.** Define and enforce the compiler's relationship with MoonLn:
target profiles, version negotiation, and the conformance harness.

**Inputs.** Target selection (CLI/manifest), MoonLn's published specification and
conformance vectors.

**Outputs.** A `TargetProfile` consumed by emission; a compatibility report; CI
results that show the emitted bytes were accepted by a real runtime.

**Boundaries.** No linking to `moonln-core`. No parsing of Luna source by the
runtime. No private ABI symbols. The compiler does not start a runtime in normal
compilation.

**Dependencies.** MoIR format model; test-only dependency on the `moonln` CLI or the
C ABI.

**Must remain independent.** Of runtime internals and of runtime release cadence.

**Future extensions.** Additional targets (a future MoIR major version, a
derivative-owned backend, a reference interpreter) behind the same profile concept;
capability schema negotiation once MoonLn defines manifests.

**Version matrix.** Four versions must agree and mismatches must name all four:
language edition, MoIR version, runtime ABI hash, capability schema version
(`[GAP]` the last two have no compiler-side format yet).

---

## 2.14 Derivative-language extension interfaces

**Responsibility.** Publish the traits and data contracts by which a specialised
language reuses or replaces pipeline stages.

**Inputs.** Derivative crates, configuration, and manifests.

**Outputs.** A stable, semver-versioned extension surface (source-level Rust API).

**Boundaries.** The extension surface must not expose private internals of the base
frontend. It must not require a stable binary plugin ABI in the first version.

**Dependencies.** All shared crates, but only their public APIs.

**Must remain independent.** Of any single derivative. The base compiler must not
contain `if dialect == …` branches.

**Future extensions.** A curated set of hook points: lexer configuration, parser
replacement, semantic passes, type-system replacement, LIR passes, backend
replacement, and diagnostic additions. See
[05-derivative-architecture.md](05-derivative-architecture.md).

---

## 2.15 Build and project metadata

**Responsibility.** Describe a project: sources, modules, edition, profile, dialect,
capabilities requested, target, entry points, dependencies, and output layout — and
drive a deterministic build.

**Inputs.** Project manifest, lockfile, CLI options, environment-independent
configuration.

**Outputs.** A resolved build plan, artifacts, a build report, and a lockfile
update when explicitly requested.

**Boundaries.** Does not fetch packages (Moon Tool's job). Does not perform network
resolution. Does not embed absolute paths or timestamps in artifacts.

**Dependencies.** Driver, module resolver, manifest parser.

**Must remain independent.** Of the frontend and backend; a derivative reuses the
same metadata model.

**Future extensions.** Workspace builds, incremental caches keyed by content hash,
and pinned external-integration contracts from AppMoon.

**Determinism rules.** Sorted iteration for all collections that reach output;
normalised relative paths in diagnostics and source maps; no wall-clock fields in
artifacts; toolchain pinned; lockfile records content hashes, not ranges.

---

## 2.16 Compiler testing infrastructure

**Responsibility.** Provide the harnesses that make every other subsystem testable:
golden snapshots, diagnostic assertions, IR assertions, conformance runners,
differential testing, and fuzzing entry points.

**Inputs.** Compiler crates as libraries; fixture corpora.

**Outputs.** Test binaries, snapshot files, and CI reports.

**Boundaries.** Test infrastructure is a **dev-dependency only**. Production
crates must not depend on it.

**Dependencies.** All crates, but only as a dev-dependency.

**Must remain independent.** Of the internal implementation: tests assert on public
behaviour (diagnostics, IR text, emitted bytes), not on private functions, except
for genuine unit tests inside a crate.

**Future extensions.** A published conformance suite for derivatives, a
mutation-testing mode for the compiler's own tests, and a differential runner
against a reference interpreter.

See [08-testing-strategy.md](08-testing-strategy.md) for the full plan.
