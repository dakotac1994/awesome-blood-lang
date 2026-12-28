# Versioning & compatibility

Blood has **no backward-compatibility guarantee before 1.0** (Anomaly's own warning). This page explains the release cadence, how version pins work, and how this list records version evidence.

## Release cadence (verified 2026-12-27)

| Version | Date | Notes |
| --- | --- | --- |
| v0.0.19 | 2026-12-22 | First public release (repo created 2026-12-12, default branch `dev`) |
| v0.0.20 | 2026-12-23 | |
| v0.0.21 | 2026-12-23 | Adds experimental Windows x86-64 binaries |
| v0.0.22 | 2026-12-24 | |
| v0.0.23 | 2026-12-25 | Cache moves to `~/.cache/blood` |
| v0.0.24 | 2026-12-26 | |
| v0.0.25 | 2026-12-27 | Targeted patch release; "No new breaking changes" per its release notes |

Near-daily releases, several with breaking changes. Release assets: macOS arm64, Linux x86_64/arm64, Windows x86_64 archives plus `SHA256SUMS.txt`, `UPGRADE.md`, `api-diff.txt`, and `api-sigs.tar.gz` — the API diff/signature files are the practical upgrade-review tools. The website changelog lagged at v0.0.23 when GitHub latest was v0.0.25; trust GitHub Releases.

## Pinning

- Projects pin a toolchain in `package.blood` (`toolchain: "X.Y.Z"`); pinned compiler versions are downloaded on demand.
- First-party `pkg/` packages are fetched at the compiler's release tag (`blood pkg add <name>`), so they track the compiler rather than versioning independently — entries for them record `blood_version: "unknown"` with that explained in notes.
- Third-party packages are git + tag (`github:owner/repo@vX.Y.Z`) with `package.lock`. There is no central registry to resolve compatibility for you.
- Community projects frequently pin exact 0.0.x releases (e.g. btorrent on 0.0.19, Blood Browser on 0.0.21). A pin is evidence of what the author tested, not a promise about newer compilers.

## How this list records versions

Each entry in [`data/blood-lang.json`](../data/blood-lang.json) has a `blood_version` field:

- The version the project **itself states or pins** (manifest `toolchain:`, README badge/statement, lockfile, install script), copied as stated.
- `"unknown"` when the project states none — never inferred from commit dates or assumed to be latest.
- For articles/benchmarks, the version tested/discussed; for official packages, `unknown` (tracks compiler tag, see above); for pgood/Aorta, `unknown` because it builds with its own pinned Blood fork rather than a stock release.

When you upgrade Blood, re-check entries whose pin lags your toolchain, and update the field only with new primary evidence (see [CONTRIBUTING.md](../CONTRIBUTING.md)).

## Upgrade guidance

1. Read the release notes + `UPGRADE.md` + `api-diff.txt` for every version you skip.
2. Run `blood check` and `blood test` on the pinned version first, then bump the pin and repeat; treat failures as expected churn, not regressions to report blindly.
3. Keep TLS/crypto behind audited terminators/libraries regardless of version until an audit exists.
4. Record the exact version in bug reports — "latest" changes daily.
