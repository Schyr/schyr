# Schyr

**Schyr** is pronounced *sheer* (/ʃɪər/), rhymes with *clear*. Like sheer fabric, you can see straight through it.

Schyr is an open-source language designed so you review **intent, effects, and contracts** instead of thousands of lines of AI-generated diffs. It compiles through a versioned IR to community-built targets (Rust first).

**Website:** [schyr.github.io](https://schyr.github.io/) (GitHub Pages, in the [Schyr.github.io](https://github.com/Schyr/Schyr.github.io) repo).

## Status

**Phase 0 is done; Phase 1 is next.** There is no compiler yet. Phase 1 is a pattern prototype (library, behavior diff, review experiment) before Phase 2 (syntax, compiler, Target SDK, Rust target).

## Workspace layout

| Path | Role | License |
| --- | --- | --- |
| `compiler/` | Parser, checker, IR | MPL-2.0 |
| `ir-spec/` | IR schema docs | — |
| `target-sdk/` | SDK for writing code generators | MPL-2.0 |
| `targets/rust/` | Reference Rust code generator | MPL-2.0 |
| `conformance/` | Suite every target must pass | MPL-2.0 |
| `tool/` | CLI / package manager (`schyr`) | MPL-2.0 |
| `std/` | Standard library | MIT OR Apache-2.0 |
| `docs/` | Project docs | — |

## Name

Schyr is the current project name. If you want to propose a completely new one, open a discussion in the **Naming** category. Proposals must pass the hard gate: bare GitHub org, crates.io, PyPI, and npm all free. Details are in [GOVERNANCE.md](https://github.com/Schyr/.github/blob/main/GOVERNANCE.md).

## Contributing

See [CONTRIBUTING](https://github.com/Schyr/.github/blob/main/CONTRIBUTING.md). Commits need a `Signed-off-by` line (Developer Certificate of Origin).

## License

Split licensing — see [LICENSE](LICENSE) and [docs/LICENSE-FAQ.md](docs/LICENSE-FAQ.md).
