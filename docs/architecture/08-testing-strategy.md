# 8. Testing Strategy

## 8.1 Principles

The reference is the engineering discipline of the .NET runtime, not its specific
design: every claim is backed by a check, the checks run in CI, and a rule that
cannot be executed is treated as a comment.

| Principle | Consequence |
| --- | --- |
| **Test behaviour, not implementation** | Public APIs, diagnostics, IR text, emitted bytes. Private unit tests exist only inside a crate. |
| **Every diagnostic has a test** | A diagnostic code without a compile-fail test is a build failure. |
| **Determinism is a test** | Compiling twice must produce identical bytes. |
| **Negative tests are first-class** | A compiler that only accepts valid programs is half-tested. |
| **The target is tested with the target** | Conformance images are checked by MoonLn when available, not only by our own decoder. |
| **No flaky tests** | Timeouts are explicit; no wall-clock assertions; no network. |
| **Fast feedback** | Unit and integration tests run in seconds; conformance and cross-platform jobs are separate. |

## 8.2 The test pyramid

```text
                 ┌──────────────────────────────┐
                 │  backend compatibility       │  real MoonLn, slow, optional
                 ├──────────────────────────────┤
                 │  end-to-end project tests    │  CLI, artifacts, exit codes
                 ├──────────────────────────────┤
                 │  conformance (MoIR vectors)  │  byte-exact, independent oracle
                 ├──────────────────────────────┤
                 │  compile-fail / regression   │  diagnostic codes, goldens
                 ├──────────────────────────────┤
                 │  integration (stage-to-stage)│  parse→check→LIR→emit
                 ├──────────────────────────────┤
                 │  unit tests per crate        │  fast, many
                 └──────────────────────────────┘
```

## 8.3 Unit tests

Scope: one crate, one behaviour, no filesystem or process.

| Crate | Representative tests |
| --- | --- |
| `lunasc-base` | Span arithmetic; line/column at empty file, no trailing newline, CRLF, multi-byte UTF-8; interner stability; deterministic ordering under shuffled insertion |
| `lunasc-syntax` | Token snapshots; CST round-trip; parser snapshots; recovery continues after an error |
| `lunasc-semantics` | Scope/shadowing/forward reference; import cycles; ambiguity errors; every expression typed on success |
| `lunasc-ir` | Builder dominance; one negative test per validator rule; textual round-trip |
| `lunasc-moir` | Byte-exact encode; decode rejection classes; limit boundaries; no panic on arbitrary bytes |
| `lunasc-driver` | Exit-code mapping; `--emit` selection; diagnostic ordering |
| `xtask` | Architecture-rule checks (a forbidden edge is detected) |

Unit tests must not depend on a fixture on disk unless the fixture is part of the
crate's own `tests/` directory.

## 8.4 Integration tests

Scope: a sequence of stages, in-process, no CLI.

Examples:

* source → parse → resolve → check → LIR, asserting the LIR text;
* source → … → LIR → emit, asserting the image bytes;
* a program with three independent errors, asserting all three diagnostics are
  reported in a stable order;
* a module graph with an import cycle, asserting the diagnostic names the cycle.

Integration tests live at the workspace root (`tests/e2e/`) so they exercise the
public API the driver uses.

## 8.5 Conformance tests

### 8.5.1 MoonLn MoIR v0 vectors

The 16 published vectors `[VERIFIED docs/02-interop/moir-v0-conformance.md]` are
vendored with their source commit recorded. For each:

1. the encoder must produce the canonical image from an LIR/IR-level description;
2. the decoder must decode it;
3. the local verifier mirror must agree;
4. the expected outcome (`N`, `trap`, `rejected`) must be produced by the test
   oracle.

**Important:** the test oracle is not the compiler's own encoder. Where possible,
the expected bytes are compared against the published hex, and execution is
compared against the published outcome. This prevents "the encoder and decoder
agree with each other" from being mistaken for correctness.

### 8.5.2 Language conformance suite

A source-level suite owned by the language project: programs plus expected
behaviour. It has three parts:

| Part | Expected | Used by |
| --- | --- | --- |
| `accept/` | Compiles, produces the specified result | Every backend |
| `reject/` | Fails with a specified diagnostic code | Frontend |
| `runtime/` | Compiles and runs, producing specified output | Backends with a runtime |

Until MoonLn can execute real programs, `runtime/` cases are executed by the
**reference interpreter** (see §8.8). MoonLn's own documentation recommends that
the reference interpreter live in the language project, not the runtime
`[VERIFIED docs/02-interop/luna-script-bootstrap.md §4]`.

### 8.5.3 Derivative conformance

A derivative claiming L1 compatibility runs the base `accept/` suite against its
compiler and publishes the result. This is the mechanical definition of "Luna
compatible" and does not require a central reviewer.

## 8.6 Negative tests (compile-fail)

Each case is a small source file plus an expectation:

```text
tests/compile-fail/type_mismatch_argument.luna
// EXPECT: LS3001
// EXPECT-LINE: 4
```

Rules:

* every diagnostic code has at least one case;
* the expectation names the **code**, not the message text (wording is not a
  contract);
* a case may expect several codes, in order;
* a case must not rely on a specific rendering width or colour.

The harness fails if a case produces an unexpected diagnostic, misses an expected
one, or produces a different code. This is the mechanism that keeps diagnostics
stable while their wording improves.

## 8.7 Regression tests

| Artifact | Golden form | Update policy |
| --- | --- | --- |
| AST/CST | Pretty-printed tree | Reviewed diff |
| HIR | Pretty-printed tree | Reviewed diff |
| LIR | Textual LIR | Reviewed diff |
| Diagnostics | Code + span list | Reviewed diff |
| MoIR image | Hex + SHA-256 | Reviewed diff; must still pass MoonLn |
| CLI output | Stdout/stderr + exit code | Reviewed diff |

Golden files are content-addressed and regenerated by `xtask`, never edited by
hand. A golden update is a reviewed change with a reason, not a reflex.

## 8.8 Differential and metamorphic testing

### Differential

A **reference interpreter** implements the language semantics directly over HIR,
with no optimization and no MoIR. It is slow and obviously correct. The optimized
LIR path and (later) MoonLn execution are compared against it on the same corpus.

This catches the class of bug that unit tests miss: an optimization or lowering
that is locally plausible but globally wrong.

### Metamorphic

| Property | Test |
| --- | --- |
| Optimization preserves behaviour | Compile with and without a pass; compare results |
| Encoding is canonical | Encode, decode, re-encode; bytes must match |
| Printing is stable | Print LIR, parse, print; text must match |
| Determinism | Compile twice in separate processes; bytes must match |
| Order independence | Shuffle module compilation order; output must match |
| Renaming | Alpha-rename locals; output must be equivalent |

## 8.9 Fuzzing

| Target | Invariant |
| --- | --- |
| Lexer | Never panics; always consumes or reports |
| Parser | Never panics; never loops; always terminates |
| LIR textual parser | Never panics |
| MoIR decoder | Never panics; rejects or accepts deterministically |
| MoIR encoder | Never emits a non-canonical image |

Fuzzing is directed first (structured mutations of valid inputs), then
coverage-guided once a nightly toolchain decision is made. The runtime already
uses 5 000 deterministic mutations as a directed substitute
`[VERIFIED docs/00-audit/implementation-status.md]`; the compiler should adopt the
same discipline from day one.

## 8.10 Memory safety and `unsafe`

All compiler crates use `#![forbid(unsafe_code)]`. If an exception is ever
required, it needs an ADR, a `SAFETY:` comment, and a Miri job in CI. The target is
zero `unsafe` in the compiler; a compiler has no performance justification for it.

## 8.11 Backend compatibility tests

These are the only tests that require MoonLn.

| Test | Mechanism | Gate |
| --- | --- | --- |
| Verifier agreement | `moonln verify <image>` for every emitted fixture | CI job with a pinned runtime |
| Execution agreement | `moonln run <image>`; compare result or trap | CI job with a pinned runtime |
| ABI agreement | Link `moonln-abi`; load and run through the C ABI | CI, Linux first |
| Conformance vectors | Replay the 16 published vectors through the runtime | CI |
| Negative agreement | A deliberately invalid image is rejected by both | CI |

If the runtime is unavailable, these jobs are skipped with a visible note, never
silently passed. The format tests (§8.5.1) still run and are the always-on gate.

## 8.12 Cross-platform and determinism

| Job | Purpose |
| --- | --- |
| Linux x86-64 | Primary |
| macOS arm64 | Pointer-width and endianness sanity (no target-specific code expected) |
| Windows x86-64 | Path handling, CRLF, process tests |
| Linux arm64 (when available) | Endianness/alignment sanity |
| `--locked` builds | Dependency reproducibility |
| Two-build byte comparison | Determinism |

Because the compiler is pure Rust with no target-specific code, cross-platform
failures should be limited to path and newline handling — which is exactly what
these jobs are for.

## 8.13 Performance testing

Performance is measured, not asserted.

| Metric | Method | Gate |
| --- | --- | --- |
| Compile time | Corpus of N modules, median of runs | Regression > 10% fails, mirroring MoonLn's harness |
| Peak memory | Allocator counter in the driver | Report only initially |
| Emitted size | Bytes per fixture | Report only |

A benchmark harness with a committed baseline is part of the initial workspace,
not a later addition. A slowdown must be visible in the commit that causes it.

## 8.14 CI pipeline

```text
fmt → clippy → unit → integration → conformance (format) →
compile-fail → regression → determinism → cross-platform →
backend compatibility (optional) → benchmarks (report/gate)
```

Rules:

* the pipeline does not stop at the first failure where failures are independent;
* `--locked` everywhere;
* the toolchain is pinned;
* optional jobs are labelled optional, and their absence is printed;
* a green run means every non-optional gate passed.

## 8.15 Coverage and quality gates

| Gate | Threshold |
| --- | --- |
| Line coverage of compiler crates | Report first; set a floor after the first stable corpus |
| Diagnostic codes with a negative test | 100% |
| Public API items with a doc comment | 100% (`#![warn(missing_docs)]`) |
| Validator rules with a negative test | 100% |
| Conformance vectors passing | 100% |
| Determinism | 100% |
| `unsafe` | 0 |

Coverage is a diagnostic, not a target. The gates that matter are the behavioural
ones: conformance, negative tests, determinism, and the absence of `unsafe`.

## 8.16 What is deliberately not tested yet

| Not tested | Why |
| --- | --- |
| MoIR v1 behaviour | It does not exist |
| Intrinsic semantics | No catalogue exists |
| Capability enforcement | No capability model exists |
| GC interaction | No heap exists |
| AOT parity | No AOT backend exists |
| Incremental compilation | Not designed yet |

Listing these is part of the strategy: a test plan that claims to cover features
that do not exist is a false assurance.
