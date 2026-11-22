# Contributing

Read [CONTRIBUTING.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/CONTRIBUTING.md) first. In short:

- Every change goes through a pull request to `main`; commits are signed off (`git commit -s`).
- Run the full gate from CONTRIBUTING.md before you push: `cargo fmt`, `clippy` with `-D warnings`, the workspace tests on stable and Rust 1.89, the doc build, `./scripts/check-non-exhaustive-guards.sh` and `cargo deny check`.
- New public types get `#[non_exhaustive]` guards; `scripts/check-non-exhaustive-guards.sh` checks them.
- `libtea-core` and `libtea-client` follow SemVer (except items marked Experimental); merges are never squashed or rebased.
- A change to CLI exit codes, JSON output or lock-file format needs a CHANGELOG entry.

Useful background: [architecture.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/docs/architecture.md), the design
notes in [docs/design](https://github.com/Mehrn0ush/libtea-rs/tree/main/docs/design), and
[interoperability.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/docs/interoperability.md) for how to test against
real servers.

Security issues: follow [SECURITY.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/SECURITY.md) and do not open a
public issue.
