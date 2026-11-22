# Troubleshooting and FAQ

**The CLI refuses my server's URL.** By default it connects only over HTTPS
to public addresses, and refuses redirects to other origins. For a local or
test server, pass `--allow-origin <origin>`. A refusal exits 1.

**`discover` exits 5.** `/discovery` did not resolve the identifier, or the
server answered 404. That is not evidence that no updates exist; check the
TEI's domain and that `https://<domain>/.well-known/tea` names the API.

**`download` exits 4.** Every declared checksum matched, but all of them are
SHA-1. Nothing was written. Pass `--allow-weak-checksums` if you accept that.

**`download` or `sync` exits 6.** A checksum did not match or could not be
computed. Nothing was written and no lock was updated. Do not use the
artifact.

**`download --signature-key` exits 8.** The signature did not verify under any
key you gave, is in a format that is not checked (OpenPGP, CMS, Sigstore
bundles), or is not published. With `--output` the file was already
written because its checksums matched; the message says not to use it.

**Exit code 3.** No credential where one is needed, or the server rejected
it. Set both `TEA_API_KEY_ID` and `TEA_API_KEY_SECRET`; a half-set pair is
a usage error (2).

**Does a successful `download` mean the artifact is authentic?** No. Exit 0
means the decoded bytes match the server's declared checksums. Only
`--signature-key` checks who signed it. See [[Concepts]].

**`brew install` stops with "Your Command Line Tools are too outdated".**
That is Homebrew's own check for formulae from taps; nothing is compiled.
Update the Command Line Tools from Software Update, then run
`brew install mehrn0ush/tap/libtea` again.

**docs.rs says "The requested version does not exist".** docs.rs builds a
new version in a queue after it reaches crates.io. Check
`cargo info libtea-client`; the page appears once the build finishes
([queue](https://docs.rs/releases/queue)).

**Which TEA versions work?** TEA 1.0.0 servers. TEA 0.x servers (for example
0.4.0) are not supported. See [compatibility.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/docs/compatibility.md).

**Which servers has it been tried against?** See
[interoperability.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/docs/interoperability.md). That is evidence for
those deployments, not universal compatibility.

**I found a bug or an interoperability problem.** Open an
[issue](https://github.com/Mehrn0ush/libtea-rs/issues). For a vulnerability,
use private reporting as described in [SECURITY.md](https://github.com/Mehrn0ush/libtea-rs/blob/main/SECURITY.md); do not
open a public issue.
