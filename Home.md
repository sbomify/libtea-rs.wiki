# libtea-rs

Independent Rust libraries and a command-line tool (`libtea`) for the
CycloneDX [Transparency Exchange API](https://github.com/CycloneDX/transparency-exchange-api)
(TEA). Use it to resolve a TEI, fetch a product release and its collections,
download SBOMs and other artifacts with their checksums checked, and record
the result in a lock file that CI can compare against later.

**Current versions:** libraries 0.2.0 (`libtea-core`, `libtea-client`),
CLI 0.2.2 (`libtea-cli`). Everything is Experimental until 0.9.

libtea-rs is not an official CycloneDX or Ecma project and has no
affiliation with any TEA server vendor. Passing its checks is not a
conformance certificate.

## Start here

- [[Getting Started]]: install the CLI and run your first commands
- [[Concepts]]: TEA, TEI, collections, artifacts, lock files, CLE and what a checksum proves
- [[CLI Cheat Sheet]]: every command and exit code on one page
- [[Using libtea in CI]]: the GitHub Action and lock-file checks
- [[Using the Libraries]]: `libtea-client` from Rust
- [[Troubleshooting and FAQ]]
- [[Project Status and Releases]]
- [[Contributing]]

## About this wiki

This wiki is a guide. The documentation in the repository is versioned with
the code and is authoritative; where the two differ, trust
[the repository docs](https://github.com/Mehrn0ush/libtea-rs/tree/main/docs) and
[README](https://github.com/Mehrn0ush/libtea-rs/blob/main/README.md).
