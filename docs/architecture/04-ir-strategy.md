# 4. IR Strategy: AST, Luna IR, MoIR

## 4.1 The question

Should Luna Script have its own intermediate representation between the AST and
MoIR, and if so, what is it for?

The answer is **yes, one IR**, because the two existing representations cannot do
the job alone:

* The **AST** is syntax. It is untyped, tree-shaped, full of sugar, and contains no
  notion of evaluation order, control flow, or dominance. Optimizing a tree and
  emitting a stack machine from it would mix language semantics with target
  encoding.
* **MoIR v0** is an eight-opcode, `i64`-only stack format with no calls, no memory,
  no aggregates, no imports, and no control flow
  `[VERIFIED docs/02-interop/moir-v0.md §8]`. It cannot even represent a function
  call, let alone the language constructs Luna Script needs.

Without Luna IR there is no target-independent place to validate a program, no
place to optimize, and no interchange format a derivative could reuse.

## 4.2 The layer count, and why not more

| Option | Layers | Verdict |
| --- | --- | --- |
| A. AST → MoIR | 1 | Rejected: no optimization, no target-neutral validation, diagnostics in stack terms, no derivative reuse. |
| B. AST → typed HIR → Luna IR → MoIR | 3 | **Chosen.** The typed HIR *is* the semantic model; it is not a separate IR crate. |
| C. AST → HIR → MIR → LIR → MoIR | 4+ | Rejected for now: each extra layer must earn its keep with a transformation that cannot be expressed in the previous one. No such transformation exists yet. |
| D. AST → derivative-specific IR → MoIR, no shared IR | 1 per derivative | Allowed for derivatives, not the default. It forfeits shared optimization, shared validation, and shared tooling. |

The chosen pipeline has **two representations** after parsing: a typed tree and
Luna IR. That is the minimum that satisfies the requirements. If a future
optimization genuinely needs a lower-level form (for example, a machine-specific
scheduling IR), it is added *inside the backend* as a private detail, not exposed as
another language-level IR.

## 4.3 What each representation owns

| Property | Untyped AST | Typed HIR | Luna IR (LIR) | MoIR |
| --- | --- | --- | --- | --- |
| Primary purpose | Syntax fidelity | Meaning | Optimization + validation | Execution |
| Typed? | No (`TypeRef` only) | Yes | Yes | No (v0: `i64` only) |
| Shape | Lossless tree + trivia | Tree | CFG of SSA basic blocks | Linear stack program |
| Names resolved? | No | Yes (`DefId`) | Yes | N/A |
| Desugared? | No | Mostly | Fully | N/A |
| Control flow explicit? | No | Structured | Yes (blocks, terminators) | No (v0: straight line) |
| Evaluation order explicit? | No | No | Yes | Yes (stack order) |
| Source spans? | Every node | Every node | Every instruction | `[GAP]` no section in v0 |
| Stable across targets? | Yes | Yes | Yes | No (versioned by runtime) |
| Owned by | Language project | Language project | Language project | MoonLn |

## 4.4 Luna IR design sketch

```text
LirModule
├── types: TypeTable            // language types, not machine types
├── functions: Vec<Function>
│   ├── id, name, signature, linkage, span
│   ├── blocks: Vec<Block>
│   │   ├── id
│   │   ├── params: Vec<ValueId>          // block arguments (SSA phi form)
│   │   ├── insts: Vec<Inst>
│   │   └── terminator: Terminator
│   └── locals/roots metadata
└── metadata: exports, imports, capabilities, debug info
```

Instruction families (initial, deliberately small):

| Family | Examples | Notes |
| --- | --- | --- |
| Constants | integer, float, string, null, unit | Language literals, not target encodings |
| Arithmetic | `add`, `sub`, `mul`, `div`, `rem`, `neg` | Carries an **overflow policy** field; the target decides checked/wrapping/trapping |
| Comparison | `eq`, `ne`, `lt`, `le`, `gt`, `ge` | Typed by operand type |
| Logic | `and`, `or`, `not` (short-circuit already lowered to CFG) | |
| Memory | `alloca`, `load`, `store`, `field`, `index` | Bounds/init checks are explicit policy flags |
| Calls | `call`, `call_indirect`, `intrinsic` | Intrinsic carries a catalogue name, not a number |
| Aggregates | `aggregate`, `extract`, `insert` | Layout is a type-system concern, not encoded here |
| Conversions | `cast`, `trunc`, `zext`, `sext`, `bitcast` | Explicit, never implicit |
| Effects | `safepoint`, `root`, `write_barrier` | Present only when the memory model requires them |
| Control | `br`, `cond_br`, `switch`, `return`, `unreachable` | One terminator per block |
| Exceptions | `throw`, `landing_pad` | Deferred until the error model is decided |

Two design rules:

1. **Semantics, not encoding.** `add` means "add per the language's rules". The
   lowering layer chooses whether that is `i64` checked add or a future
   `moonln.int.checked_add` intrinsic.
2. **Policy is explicit.** Overflow, bounds, null, and initialization behaviour are
   fields on instructions, not implicit conventions. This is what lets two targets
   (or a derivative) lower the same LIR differently without changing the frontend.

## 4.5 What LIR must preserve

These are the requirements that justify LIR's existence. If any is dropped, the
layer stops paying for itself.

| Preserved information | Why |
| --- | --- |
| Source span on every instruction | Diagnostics, source maps, debugging, trap attribution |
| Full language type on every value | Validation, optimization, correct lowering, reflection metadata |
| Explicit CFG and SSA | Optimization, dominance-based checks, deterministic lowering |
| Effect and safepoint annotations | Precise GC cooperation, correct reordering limits |
| Call and intrinsic identity | Verification against an intrinsic catalogue, ABI checks |
| Export/import signatures | Manifest generation and call-protocol validation |
| Language edition/profile metadata | Compatibility checks |
| Constant-evaluation results | Diagnostics ("this is always false") and folding |

## 4.6 What LIR must not contain

| Excluded | Reason |
| --- | --- |
| MoIR opcodes or byte offsets | Would make LIR target-specific and prevent reuse |
| MoonLn ABI structs, handles, status codes | The language is not the runtime's ABI |
| Intrinsic numeric ids | Names are the contract; numbers are a runtime detail |
| Register/stack allocation decisions | Backend concern |
| Syntax sugar | Desugared before LIR |
| Parser or symbol-table references | LIR must be self-contained |

## 4.7 Validation strategy

Validation is a separate pass over a constructed module, not assertions inside the
builder. Initial rules:

1. exactly one entry block, and it has no predecessors;
2. every block ends in exactly one terminator;
3. every SSA use is dominated by its definition;
4. every value is defined exactly once;
5. every type is well-formed and every instruction's operand types match;
6. every call matches a declared signature;
7. every instruction carries a valid span;
8. every block is reachable from the entry, or explicitly marked unreachable with
   a reason;
9. every intrinsic name is present in the declared catalogue;
10. every safepoint lists exactly the roots live at that point.

Rules 1–9 are target-neutral and belong to `lunasc-ir`. Rule 10 becomes meaningful
only once the memory model is decided (`[OPEN]`).

## 4.8 Optimization

Optimizations are LIR → LIR passes. The initial set is deliberately conservative:

| Pass | Purpose | Risk |
| --- | --- | --- |
| Constant folding | Evaluate pure constant expressions | Must respect overflow policy |
| Dead code elimination | Remove unused pure values | Must not remove effects |
| Simplify CFG | Merge blocks, remove empty branches | Must preserve spans on merged instructions |
| Copy propagation | Remove redundant copies | Must preserve debug locations |
| Inlining (later) | Remove call overhead | Must respect recursion and code size |

Each pass must be **observably semantics-preserving**. The testing strategy uses
metamorphic tests: compile a corpus with and without the pass and compare the
program's observable results (through the reference interpreter and, where
expressible, the runtime).

Aggressive optimizations (loop transforms, vectorisation, devirtualisation) are
deferred until the type system and memory model are settled. Designing them against
an undecided model would produce work that is thrown away.

## 4.9 Lowering to MoIR

Lowering is where LIR meets a concrete target. It is split into three steps:

1. **Legality check.** For every LIR construct, ask the `TargetProfile` whether it
   can be expressed. If not, emit a diagnostic naming the construct and the target
   limitation. No partial emission.
2. **Target-specific lowering.** Convert SSA to the target's form. For MoIR v0 this
   means linearising a straight-line function into stack operations and selecting
   `const`/`add`/`sub`/`mul`/`div`/`dup`/`drop`/`ret`.
3. **Encoding.** Emit the canonical byte image, validate it against the format
   model, and (in CI) against the real runtime.

### The v0 reality, stated plainly

MoIR v0 has no calls, memory, aggregates, imports, host calls, or control flow
`[VERIFIED docs/02-interop/moir-v0.md §8]`. Its verifier requires exactly one `ret`
as the last instruction, with exactly one value on the stack
`[VERIFIED crates/moonln-core/src/verify.rs]`. Therefore:

* a module is a single `i64` expression;
* `Function main() { return 1 + 2; }` can be lowered, once the entry-point
  contract (`U-07`) fixes how a Luna entry point maps to a module result;
* `luna.print("Hello, ${name}")` **cannot**, because there is no host call, no
  string type, and no capability model;
* `Function sum(a, b) { return a + b; }` **cannot** be compiled as a reusable
  function, because there are no calls and no module exports;
* the `using`/`namespace`/`import` system **cannot** be exercised end to end.

The backend must say this in a diagnostic, not fail obscurely and not pretend.
This is why the target profile exists: it is the machine-checkable statement of
what the target can do, derived from the published specification.

## 4.10 Versioning

| Artifact | Versioned by | Compatibility rule |
| --- | --- | --- |
| AST / CST node schema | Compiler minor version | Internal; tools may pin a compiler version |
| LIR | Explicit `LIR_VERSION` | Internal; bumped when instruction semantics change |
| LIR textual form | Same as LIR | Debug/test aid; not a public contract |
| Extension traits | Semver of `lunasc-api` | Breaking changes require a major |
| MoIR emitter | `MoIRVersion` | One emitter per runtime format version |

LIR is **internal**. Making it a public, stable contract would freeze optimization
opportunities and force the same compatibility burden as MoIR, with no external
consumer that requires it. Derivatives that want a stable IR should translate to
MoIR, or pin a compiler version.

## 4.11 Summary

* Luna IR is necessary because the AST is too high-level and MoIR v0 is too
  limited; neither can be the place where validation, optimization, and lowering
  happen.
* There is exactly **one** Luna IR. Typed HIR is the semantic model, not another
  IR.
* LIR is target-independent, semantics-preserving, span-carrying, and explicitly
  policy-annotated.
* MoIR is an external, versioned execution format. The compiler treats it as a
  contract and refuses to invent capabilities.
* Derivatives may own their own IR; Luna IR is the standard interchange, not a
  requirement. See [05-derivative-architecture.md](05-derivative-architecture.md).
