<div align="center">

# Luna Script

**A language built on the MoonLn runtime, not inside it.**

`status: paused` · `architecture proposal only`

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-paused-lightgrey.svg)](#status)

</div>

---

Luna Script is the language of the Moon platform. It is designed with first-class, native
integration with MoonLn, and it is a separate project: the language is built *on* the runtime, not
inside it. Other languages reach the same runtime through the C ABI.

## Status

Construction is **paused**. This repository contains a compiler architecture proposal — ten design
documents covering the pipeline, sixteen subsystems, the proposed Rust workspace, IR strategy, the
MoonLn integration boundary, the testing strategy, eight ADR drafts and the decisions that remain
open.

There is **no compiler, no grammar and no Cargo workspace** here, and this repository does not imply
otherwise. It will be rebuilt on top of MoonLn.

## Architecture documents

| # | Document | Answers |
| --- | --- | --- |
| 1 | [Architecture overview](docs/architecture/01-architecture-overview.md) | What is the pipeline, what are its stages, what are the invariants? |
| 2 | [Subsystem specifications](docs/architecture/02-subsystems.md) | For each of the sixteen subsystems: responsibility, inputs, outputs, boundaries |
| 3 | [Rust workspace proposal](docs/architecture/03-rust-workspace.md) | Which crates, why, with which dependencies and tests |
| 4 | [IR strategy](docs/architecture/04-ir-strategy.md) | Is a Luna IR necessary? How does it relate to AST and MoIR? |
| 5 | [Derivative architecture](docs/architecture/05-derivative-architecture.md) | How specialised languages reuse infrastructure without sharing every rule |
| 6 | [MoonLn integration](docs/architecture/06-moonln-integration.md) | What is verified today, what is planned, what the backend may assume |
| 7 | [AppMoon boundary](docs/architecture/07-appmoon-boundary.md) | How external ecosystems integrate later without coupling the compiler |
| 8 | [Testing strategy](docs/architecture/08-testing-strategy.md) | Unit, integration, conformance, negative, regression and backend compatibility testing |
| 9 | [ADR drafts](docs/architecture/09-adr-drafts.md) | Eight proposed decisions, each with alternatives and consequences |
| 10 | [Unresolved decisions](docs/architecture/10-unresolved-decisions.md) | What only the language owner can decide |

Start with the [proposal index](docs/architecture/README.md), which states the reading order and the
boundary of what these documents do and do not establish.

## Related projects

| Project | Relationship |
| --- | --- |
| [MoonLn](https://github.com/Luna-Productions/MoonLn-Runtime) | The runtime this language targets. Eight opcodes today; no Luna Script program compiles to them yet |
| [AvanT](https://github.com/Luna-Productions/AvanT-framework) | The construction framework the wider ecosystem builds on |
| [Documentation](https://luna-productions.github.io/luna-docs/) | Company, divisions and project status |

## Contributing

The project is paused, so code contributions are not being accepted. Review comments on the
architecture documents are welcome through issues.

## License

[Apache-2.0](LICENSE).
