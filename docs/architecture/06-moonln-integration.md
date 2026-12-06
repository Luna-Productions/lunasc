# 6. MoonLn Integration Strategy

This document is the evidence base for every runtime-related decision in the
proposal. It distinguishes what is **implemented and tested today** from what is
**documented but not implemented**, and it states what the compiler may rely on.

**Evidence source.** `Luna-Productions/MoonLn-Runtime`, commit
`38bb240ab27fc909cc0662166daf81ce47971ed8` (2026-11-30), cloned read-only. The
project's `md` directory referenced in the brief does not exist in this workspace;
the upstream repository was inspected instead. MoonLn was not modified.

## 6.1 Verified runtime facts

### 6.1.1 MoIR v0 — the only executable format

`[VERIFIED docs/02-interop/moir-v0.md]` and
`[VERIFIED crates/moonln-core/src/moir.rs]`:

| Property | Value |
| --- | --- |
| Magic | ASCII `MLIR` at offset 0 (4 bytes) |
| Version | `u16` little-endian at offset 4; v0 is `0` |
| Flags | `u16` little-endian at offset 6; must be `0` |
| Instruction count | `u32` little-endian at offset 8 |
| Instructions | From offset 12, back to back |
| Alignment / sections | None. No section table. |
| Largest image | 1 MiB (`MAX_MODULE_BYTES = 1 << 20`) |
| Deepest operand stack | 256 (`MAX_STACK`) |
| Default step budget | 1 048 576 (`DEFAULT_STEP_BUDGET`) |

Instruction set (`[VERIFIED crates/moonln-core/src/moir.rs]`):

| Opcode | Mnemonic | Encoding | Stack effect | Traps |
| --- | --- | --- | --- | --- |
| `0x01` | `const` | opcode + `i64` LE (9 bytes) | `→ a` | never |
| `0x02` | `add` | 1 byte | `a b → a+b` | overflow |
| `0x03` | `sub` | 1 byte | `a b → a-b` | overflow |
| `0x04` | `mul` | 1 byte | `a b → a*b` | overflow |
| `0x05` | `div` | 1 byte | `a b → a/b` (truncates toward zero) | divide by zero, `i64::MIN / -1` |
| `0x06` | `dup` | 1 byte | `a → a a` | never |
| `0x07` | `drop` | 1 byte | `a →` | never |
| `0x08` | `ret` | 1 byte | `a →` (ends the module) | never |

Verifier rules, in order `[VERIFIED crates/moonln-core/src/verify.rs]`:

1. the program has at least one instruction;
2. no instruction consumes more operands than the stack holds;
3. the stack never exceeds 256 slots;
4. `ret` appears exactly once, as the last instruction;
5. `ret` is reached with exactly one value on the stack.

Consequence: **a v0 module is a single straight-line `i64` expression that returns
one value.** There is no call, no frame, no heap, no aggregate, no import, no host
call, no branch, and no type other than `i64`.

### 6.1.2 What v0 deliberately does not have

`[VERIFIED docs/02-interop/moir-v0.md §8]`:

| Missing | Depends on |
| --- | --- |
| Calls, frames, recursion | `O-03` (value representation) |
| Linear memory, load/store | `O-03` |
| Types other than `i64` | `O-03` |
| Imports and exports | `O-04` (module system) |
| Host calls | Capabilities (ADR-0006) and the ABI function surface |
| Control flow | `O-03` |

The document states v1 will be a **new version**, not a reinterpretation of v0.

### 6.1.3 The ABI

`[VERIFIED ffi/include/moonln.h]` and
`[VERIFIED docs/00-audit/implementation-status.md]`:

Nine exported functions:

`moonln_abi_version`, `moonln_status_name`, `moonln_status_class`,
`moonln_context_create`, `moonln_context_destroy`, `moonln_module_load`,
`moonln_module_unload`, `moonln_module_run`, `moonln_context_diagnostic`.

Status codes 0–12 are frozen: `OK`, `INVALID_ARGUMENT`, `ABI_MISMATCH`,
`OUT_OF_MEMORY`, `VERIFY`, `MISSING_DEP`, `CAPABILITY_DENIED`,
`UNKNOWN_CAPABILITY`, `TRAP`, `BUDGET_EXCEEDED`, `CANCELLED`, `PANIC`,
`STALE_HANDLE`.

The ABI carries `i64` only. Handles are 8 bytes (slot index + generation), strings
are pointer + length, and a diagnostic is a fixed 544-byte record.

### 6.1.4 Conformance vectors

`[VERIFIED docs/02-interop/moir-v0-conformance.md]`: 16 published byte images with
expected outcomes (`N`, `trap`, or `rejected`), executed independently by the Rust
core, the C ABI, and the .NET binding. They are append-only within v0.

This is the single most useful artifact for the compiler: a front-end can test its
encoder and its reading of the format without linking anything.

### 6.1.5 Tested consumers

`[VERIFIED docs/00-audit/implementation-status.md]`: Rust core, C ABI (176 checks),
C++ (10 checks), C# binding (138 checks), and the `moonln` CLI (`run`, `verify`,
`inspect`). CI builds with .NET removed from `PATH`, proving the runtime does not
require .NET.

## 6.2 Documented but not implemented

`[VERIFIED docs/00-audit/implementation-status.md §3]`:

| Area | State |
| --- | --- |
| Value representation (`O-03`) | Decided by evidence, not implemented |
| Heap and collector (`O-04`) | Not started |
| Control flow, calls, linear memory | Not in v0 |
| Module imports, exports, packages | Not started |
| Capability model | Not started |
| AOT / JIT | Prototype only (spike S3) |
| .NetMoon | Not started |
| Luna Script front-end | Not started; separate repository |
| Intrinsic catalogue | Not started; ADR-0007 has no file |

## 6.3 Gaps and inconsistencies found

These are reported because the compiler must not build on them.

| Gap | Evidence | Impact on the compiler |
| --- | --- | --- |
| **No container format beyond the 12-byte image** | `ADR-0005` is cited as the owner of the module format (`docs/02-interop/luna-script-bootstrap.md §3`) but no `ADR-0005` file exists in `docs/03-decisions/`. | No manifest, no import table, no debug section. The compiler must emit a bare v0 image and treat metadata as a sidecar. |
| **No source maps in v0** | The image layout has no section table (`moir-v0.md §2`), yet the integration contract promises "source map (IR offset → file/line/column)" (`luna-script-integration.md §3`). | The compiler cannot embed source locations in a v0 image. A sidecar is the only non-inventive option. |
| **No intrinsic catalogue** | `ADR-0007` referenced, no file; catalogue state "Not started". | No intrinsic name can be emitted or validated. |
| **No capability manifest** | `ADR-0006` referenced, no file; state "Not started". | `luna.print` and all host interaction are blocked. |
| **Value model undecided** | `O-03` open; `ADR-0003` Proposed. | No type beyond `i64` can be lowered. |
| **Docs disagree on decision count** | `README.md` says "Six decisions are waiting"; `docs/03-decisions/ADR-index.md` says "Seven ADRs are Proposed" (ADR-0016 is the seventh). | Documentation-only, but it shows why the compiler must pin to a commit and a specification, not to prose. |
| **`md` directory absent** | Workspace contains only `README.md` and `LICENSE`. | Evidence was taken from upstream. |

## 6.4 What the compiler may rely on today

| Capability | Status | Compiler use |
| --- | --- | --- |
| Encode a v0 image that MoonLn verifies | Verified | The v0 backend target |
| Decode/verify semantics of v0 | Verified | A test mirror plus the published vectors |
| Exact trap taxonomy for v0 arithmetic | Verified | Map `add`/`sub`/`mul` overflow and `div` traps to language diagnostics |
| `i64` result from a module | Verified | The only observable output today |
| Stable status codes 0–12 | Verified | Error mapping in integration tests |
| C ABI as a stable boundary | Implemented, ADR Proposed | Optional integration tests through the real ABI |
| Calls, memory, strings, imports, host I/O | **Not available** | Must be refused with a diagnostic |

## 6.5 What the compiler must not assume

| Prohibited assumption | Why |
| --- | --- |
| That MoIR v1 exists or has a known shape | It is specified only as "a new version"; no layout is published |
| That an intrinsic exists | No catalogue exists; names and semantics are not defined |
| That a manifest/container exists | ADR-0005 has no text and no file |
| That source maps can be embedded | v0 has no section table |
| That `moonln-core` is a library dependency | It is an internal runtime crate; linking it couples releases and violates the runtime's own ownership split |
| That a derivative gets runtime changes | E7 (runtime fork) is unsupported on both sides |
| That `i64` overflow wraps | MoonLn traps on overflow; the language may choose otherwise, but the target does not |

## 6.6 The target-profile mechanism

The compiler models the target as data, not as compile-time assumptions:

```text
TargetProfile
├── moir_version: MoIRVersion          // 0 today
├── limits: MoIRLimits                 // 1 MiB, 256 stack, 1 048 576 steps
├── supported_instructions: BitSet     // from the published spec
├── supported_types: TypeSet           // i64 only in v0
├── supports_calls: bool               // false in v0
├── supports_memory: bool              // false in v0
├── supports_control_flow: bool        // false in v0
├── intrinsics: IntrinsicSet           // empty until a catalogue exists
├── abi_hash: Option<Hash>             // no compiler-side format yet
└── capability_schema: Option<Version> // no compiler-side format yet
```

Emission is a two-step gate:

1. **Legality.** For every LIR construct, check the profile. Unsupported →
   `LS5xxx` diagnostic naming the construct and the target limitation. No bytes are
   written for that module.
2. **Emission.** Encode only supported constructs, validate the canonical form,
   then (in CI) hand the bytes to MoonLn.

This is how the compiler stays honest as MoIR evolves: a new MoIR version is a new
profile plus a new emitter, not a rewrite of the frontend.

## 6.7 Version negotiation

Four versions must agree; a mismatch must name all four
`[VERIFIED docs/02-interop/luna-script-integration.md §5]`:

| Version | Owner | Compiler behaviour |
| --- | --- | --- |
| Language edition | Luna Script | Enforced by the frontend; recorded in the manifest |
| MoIR version | MoonLn | Selected by the target profile; encoded in the image header |
| Runtime ABI hash | MoonLn | `[GAP]` no compiler-side format yet; must not be invented |
| Capability schema | MoonLn | `[GAP]` no compiler-side format yet; must not be invented |

Until the two gaps are closed, the compiler emits a bare v0 image and a **sidecar
build record** containing what it knows. The sidecar is not part of the MoIR
contract and must not be described as such.

## 6.8 A worked, verifiable example

This program's computation is expressible in v0, assuming the entry-point
decision (`U-07`) maps `main(): Int` to the module result:

```luna
Function main(): Int {
    return (2 + 3) * 4;
}
```

The published worked example `[VERIFIED docs/02-interop/moir-v0.md §6]` is exactly
this computation:

```text
4d 4c 49 52   magic "MLIR"
00 00         version 0
00 00         flags 0
06 00 00 00   six instructions
01 02 00 00 00 00 00 00 00   const 2
01 03 00 00 00 00 00 00 00   const 3
02                           add
01 04 00 00 00 00 00 00 00   const 4
04                           mul
08                           ret
```

42 bytes, result `20`. The compiler's first end-to-end test should reproduce this
image byte for byte, and then run the 16 conformance vectors.

This program is **not** expressible, and the compiler must say so:

```luna
Function main() {
    luna.print("Hello, Luna!");
}
```

Reasons, all verified: no host calls, no string type, no capability model, no
intrinsic catalogue, and `ret` must return exactly one `i64`.

## 6.9 Integration testing without coupling

The compiler must build and run with no MoonLn installed. Integration is therefore
opt-in:

| Level | Mechanism | When |
| --- | --- | --- |
| **Format conformance** | Vendored copy of the 16 vectors; encoder/decoder tested byte-exactly | Always, no runtime needed |
| **Verifier agreement** | Optional job that runs `moonln verify <image>` and compares status | CI when a runtime binary is available |
| **Execution agreement** | Optional job that runs `moonln run <image>` and compares the `i64` result or trap | CI when a runtime binary is available |
| **ABI agreement** | Optional C/Rust test that calls `moonln_module_load` / `run` through the real library | CI, Linux first |

The vendored vectors are a copy, not a fork: they are pinned by commit hash, and a
new MoonLn release that appends a vector is a reviewed update. If the vendored copy
and the runtime disagree, the runtime wins and the compiler has a bug.

## 6.10 Summary

* MoonLn today executes an eight-opcode, `i64`-only stack format with no calls,
  memory, aggregates, imports, or control flow.
* Therefore **no realistic Luna Script program can be compiled to MoonLn yet**.
  MoonLn's own documentation says the same (`framework-requirements.md §6`).
* The compiler can and should target v0 for pipeline validation, arithmetic
  semantics, and conformance, using the published vectors.
* The backend is built around a target profile so that MoIR v1 and the intrinsic
  catalogue can be adopted without redesigning the frontend.
* The compiler must not link runtime internals, invent MoIR capabilities, or claim
  source maps and manifests that do not exist.
