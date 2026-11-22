# Project Status and Releases

| Crate | Version | Where |
| --- | --- | --- |
| `libtea-core` | 0.2.0 | [crates.io](https://crates.io/crates/libtea-core), [docs.rs](https://docs.rs/libtea-core) |
| `libtea-client` | 0.2.0 | [crates.io](https://crates.io/crates/libtea-client), [docs.rs](https://docs.rs/libtea-client) |
| `libtea-cli` | 0.2.2 | [crates.io](https://crates.io/crates/libtea-cli), [GitHub Releases](https://github.com/Mehrn0ush/libtea-rs/releases), Homebrew |

Up to 0.1.8 all crates shared one version; since then the CLI is versioned
separately from the libraries. Library releases are tagged `libs-v<version>`
and CLI releases `v<version>`. What changed in each release is in the
[CHANGELOG](https://github.com/Mehrn0ush/libtea-rs/blob/main/CHANGELOG.md).

## How a release is made

The release workflow builds the binaries for seven targets, writes
`SHA256SUMS` and a CycloneDX SBOM, attests build provenance, and creates a
draft release. A maintainer publishes the crates and the release by hand,
and GitHub releases are immutable once published. The full process is in
[release-checklist.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/docs/release-checklist.md).

## Stability

Experimental until 0.9; expect breaking changes before 1.0. The libraries
follow SemVer, checked in CI; items marked Experimental can change in a 0.x
minor release. The CLI's exit codes and JSON output are part of its contract
and change only with a CHANGELOG entry.

## Open work

See the [issues](https://github.com/Mehrn0ush/libtea-rs/issues). Container
images (issue #17) are not provided yet.
