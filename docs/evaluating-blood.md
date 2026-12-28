# Evaluating Blood: production-risk guidance

Blood is **early pre-alpha**. This page collects the risk facts a team should weigh before adopting it for anything beyond experiments, side projects, and evaluation. Sources are Anomaly's own README/SECURITY.md and the primary repos in [`data/blood-lang.json`](../data/blood-lang.json), checked 2026-12-27 (latest release then: v0.0.25, six days after the first public release).

## Anomaly's own warnings

> "Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0. The ownership checker has known gaps. The cryptography and TLS are unaudited. Do not use them in production." — README

> "Known gaps: the ownership checker is early pre-alpha and still accepts some unsafe programs." — SECURITY.md

> "Contracts: `requires` and `ensures` are checked while the program runs. They are not proofs." — SECURITY.md

> "Windows support is experimental throughout `0.x`." — SECURITY.md

Unaudited scope (SECURITY.md): `std.crypto`, BLAKE3 in `std.hash`, `pkg/bls`, `pkg/jwt`, `pkg/kzg`, `pkg/merkle`, `pkg/secp256k1`, `pkg/tls`, `pkg/tls/io`, `pkg/http/tls`, "and anything built on them." CI constant-time checks and test vectors exist, but "That is not an audit." Anomaly's own updater downloads through `curl`/`gh` rather than its TLS stack. Production advice from Anomaly: terminate TLS in front of Blood (Caddy/nginx/HAProxy/Cloudflare) or link an audited native library.

## Risk checklist

- **Compatibility:** no backward compatibility before 1.0; v0.0.19 → v0.0.25 in six days, several releases with breaking changes. Pin an exact toolchain version (`toolchain:` in `package.blood`) and budget upgrade work per release. Many community projects pin exact 0.0.x versions and will break or lag — the JSON records each entry's stated pin.
- **Memory safety:** the ownership checker is the headline safety story and it has known gaps that accept some unsafe programs. Do not treat "it compiled" as a safety proof, especially for parsers/network-facing code.
- **Crypto/TLS:** unaudited (above). This propagates to official http/grpc/pg/redis packages and most community network SDKs, browsers, and auth libraries in this list. Browsers in the list (Blood Browser, Hemoglobin, Cyclops, Vixen) explicitly state no security audit — do not open untrusted pages on a machine with secrets.
- **Supply chain:** no central registry; third-party packages are git+tag. Release archives come from Anomaly's CI (early releases were described as private/non-reproducible CI with a ~49 MB bootstrap binary in launch coverage). Several official repos (Thorn, casket, thorn-packages) have **no LICENSE file** — license recorded as `unknown` in this list; get clarity before redistributing.
- **Tooling maturity:** LSP lacks completion/rename/references; no official formatter; official editor extensions may not start the LSP; debugger story is CodeLLDB on `--dev --symbols` (broken on Windows at verification time); no official Docker image; Linguist doesn't detect `.blood`.
- **Ecosystem depth:** enormous launch-week energy (`topic:blood-lang` passed 1,100 repos in five days) but almost everything is days old, single-maintainer, and version-pinned. Flagship domains are real (three from-scratch browser engines, three distinct llama.blood inference engines, embedded DB engines) yet none is production-hardened. Desktop/productivity is thinnest; there is no standalone Blood-native database server, no embeddings-model implementation, and no office suite.
- **Governance:** single-vendor (Anomaly), outside PRs not taken, no RFC process/Discussions/blog at verification time. Roadmap and compatibility commitments are whatever Anomaly publishes in releases.
- **Benchmarks:** headline speed claims rest on exploratory pre-launch receipts (see README Benchmarks section). Attribute every number; re-measure on your workload and hardware before deciding.

## Reasonable uses today

- Learning/evaluation, prototypes, internal tools with pinned versions and no secrets.
- Contributions to the ecosystem (libraries, editor tooling, docs) with eyes open about churn.
- Performance experiments where you re-run benchmarks yourself.

## Revisit triggers

A stated compatibility commitment (1.0 or a stable line), the ownership-gap list substantially closed, an independent crypto/TLS audit, and evidence of Anomaly shipping its own production software (e.g. OpenCode) in Blood would each materially change this assessment. Track changes in [status-changes.md](status-changes.md).
