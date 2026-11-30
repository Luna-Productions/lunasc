# 7. AppMoon Integration Boundary

## 7.1 The requirement

AppMoon is the Luna ecosystem pillar for interfaces, design, and external
technology integration. Luna Script has a declarative integration concept: the
developer explicitly requests an external ecosystem, AppMoon negotiates
interoperability, both sides establish explicit contracts, existing frameworks
retain their identity, similar components may coexist, and the developer makes the
final choice.

The architecture must support that capability **later** without making AppMoon a
dependency of the initial compiler. No verified technical requirement in the
current runtime justifies such a dependency.

## 7.2 The directive is not grammar yet

The following is the concept as provided. It is **illustrative and provisional**,
not a grammar to implement and not a syntax to correct:

```text
using moonLn
using moonLn.web = {
    MoonWeb Webcomponents
    AppMoon dothub { "react*" }
)
}
```

This proposal deliberately does **not**:

* finalise the delimiters, keywords, or nesting;
* decide whether `using moonLn` is a namespace import and
  `using moonLn.web = { … }` a directive, or whether both are one construct;
* assign meaning to `Webcomponents`, `dothub`, or `"react*"`;
* specify how a wildcard selects components.

Those are language and product decisions. The architecture only fixes the
**boundary**: whatever the final syntax is, it produces an *external integration
directive* that is resolved outside the compiler core.

## 7.3 The boundary in one picture

```text
Luna source with an integration directive
        │
        ▼
┌───────────────────────┐
│ Luna Script compiler  │   parses the directive as an opaque,
│ (core)                │   span-carrying AST node; performs no I/O
└──────────┬────────────┘
           │ unresolved directive + project manifest
           ▼
┌───────────────────────┐
│ AppMoon integration   │   contacts providers, negotiates contracts,
│ resolver (external)   │   asks the developer to choose when ambiguous
└──────────┬────────────┘
           │ materialised artifacts (pinned)
           ▼
  generated .luna modules  +  contract manifest  +  lockfile entries
           │
           ▼
┌───────────────────────┐
│ Luna Script compiler  │   compiles generated modules as ordinary source
│ (core)                │   no network, no framework knowledge
└──────────┬────────────┘
           ▼
        MoIR image(s)  →  MoonLn verify/load/execute
```

The compiler is invoked twice in the conceptual flow, but it is the **same**
compiler with the same inputs-plus-generated-sources. The resolver is a separate
program. Nothing in the compiler knows the word "React".

## 7.4 Why out-of-process, and why pinned

| Property | In-compiler negotiation | Out-of-process, materialised |
| --- | --- | --- |
| Reproducible builds | Fails: network state changes results | Holds: contracts are pinned by content hash |
| Offline builds | Impossible | Possible from the lockfile and cached artifacts |
| Compiler attack surface | Network + untrusted metadata inside the compiler | Compiler sees only source text |
| Determinism (I-5) | Broken by remote state | Preserved |
| Developer choice | Easy to hide a default | Ambiguity must be surfaced explicitly |
| Build latency | Network on every build | Cached |

The brief's requirement that "no component or framework may be silently replaced"
is only enforceable if the chosen contracts are **recorded**. A negotiation that
happens inside the compiler on every build cannot guarantee that.

## 7.5 The materialised contract

The resolver emits three kinds of artifact. Their schemas are `[OPEN]`, but their
roles are architectural:

### 7.5.1 Generated source modules

Ordinary `.luna` files that declare the imported components, their properties,
events, methods, and types. The compiler treats them exactly like hand-written
source. This is the key decoupling: **external integration becomes generated Luna
source, not a compiler feature.**

### 7.5.2 Contract manifest

A machine-readable record per provider and per component:

| Field | Meaning |
| --- | --- |
| `provider` | Stable provider identity (for example, a package or registry id) |
| `provider_version` | Exact version or content hash |
| `component_id` | Stable identity; two similar components keep distinct ids |
| `props`, `events`, `methods` | The negotiated surface |
| `capabilities` | What the component needs from MoonLn, as *requests* |
| `contract_schema` | Version of the contract format itself |
| `provenance` | Where it came from and how it was verified |

### 7.5.3 Lockfile entries

Content hashes for every generated module, contract, and provider artifact. A build
is reproducible only if every input is pinned; a wildcard such as `"react*"` is
resolved **once** and then frozen.

## 7.6 Identity and developer choice

| Rule | Mechanism |
| --- | --- |
| Existing frameworks retain identity | `provider` + `component_id` are never rewritten into a Luna-native name |
| Similar components may coexist | Distinct ids; no global name merging |
| No silent replacement | A resolution that would substitute one provider for another is an error |
| Developer makes the final choice | Ambiguity produces a diagnostic listing candidates; the resolver does not pick one by default |
| Explicit contracts | Every imported surface is written into the contract manifest before compilation |

This is stricter than a typical package resolver. It is what the brief asks for,
and it is also the only way to make the result auditable.

## 7.7 MoonLn's role

MoonLn provides the runtime infrastructure the project requests. It does not select
frameworks.

| Layer | Selects frameworks? | Grants authority? |
| --- | --- | --- |
| AppMoon resolver | Negotiates and records, developer chooses | No |
| Contract manifest | Declares requested capabilities | No |
| MoonLn Context creation | — | Yes: grants or denies requested capabilities |
| Luna Script compiler | — | No: records requests only |

The separation matches MoonLn's deny-by-default capability model
`[VERIFIED docs/01-architecture/architecture-specification.md §10]` and its rule
that the loader never fetches or resolves dependencies
`[VERIFIED architecture-specification.md §9.3]`.

## 7.8 The compiler-side seam

The compiler needs exactly one extension point, and it must be inert by default:

```text
trait ExternalModuleProvider {
    /// Resolve directives into generated source and metadata.
    /// The default implementation refuses: the core compiler has no resolver.
    fn materialise(
        &self,
        directives: &[IntegrationDirective],
        project: &ProjectConfig,
    ) -> Result<MaterialisedModules, IntegrationError>;
}
```

Rules:

1. The **default** provider returns a diagnostic: "external integrations require
   the AppMoon resolver; run `<tool>` to materialise them". It must not silently
   ignore a directive.
2. The compiler never implements network access, even behind a flag.
3. The resolver's output is treated as **untrusted source**: it is parsed,
   resolved, and type-checked like any other input. Generated code gets no
   privileges.
4. The generated modules are part of the build graph and appear in the lockfile.

## 7.9 Security and failure model

| Threat / failure | Mitigation |
| --- | --- |
| Malicious provider output | Treated as untrusted source; no privileged compiler path |
| Capability escalation | Contracts *request*; only the MoonLn Context grants |
| Dependency confusion | Provider identity is explicit and pinned by content hash |
| Non-reproducible build | Lockfile + cached artifacts; offline rebuild required |
| Provider disappears | Build still works from the cache and lockfile |
| Ambiguous component | Error with candidates; never a default choice |
| Contract schema drift | Versioned contract; compiler validates the version it consumes |

## 7.10 What is explicitly deferred

| Deferred | Why |
| --- | --- |
| Final directive grammar | Language decision; not needed to fix the boundary |
| Contract schema | Needs real provider requirements; inventing it now would be guesswork |
| Resolver protocol | A tool concern, not a compiler concern |
| Component model semantics | Depends on the object model (`O-05`) and the runtime's capability model |
| Generated-code optimisation | Premature; correctness first |

## 7.11 Trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Resolver outside the compiler | Reproducibility, safety, offline builds | An extra tool and a two-step workflow |
| Materialise to ordinary source | Zero compiler coupling; generated code is debuggable | Generated-code volume; source maps must cover it |
| Pin contracts by content hash | Auditable, reproducible | Lockfile churn on provider updates |
| Refuse ambiguity | Meets "developer chooses" | More prompts; no convenient default |
| No AppMoon dependency initially | The compiler ships independently | Integration is unavailable until the resolver exists |

## 7.12 Summary

AppMoon integration is a **build-time, out-of-process negotiation** whose result is
pinned generated source plus an explicit contract. The compiler core parses a
directive, refuses to resolve it, and compiles the materialised result as ordinary
Luna Script. No network, no framework knowledge, no silent substitution, and no
AppMoon dependency in the initial compiler.
