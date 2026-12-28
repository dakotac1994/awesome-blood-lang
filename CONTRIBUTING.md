# Contributing to Awesome Blood Lang

Thanks for helping keep this list accurate. Blood moves daily and this repo has strict honesty rules — please read them before opening a PR.

## Scope

- **In scope:** Anomaly's Blood ([anomalyco/blood](https://github.com/anomalyco/blood)) — official resources, learning material, editor/developer tooling, flagship application domains (browsers & web engines, databases & storage, AI inference & ML, networking/servers, systems/OS/embedded/WASM, games/graphics/media, desktop/office/productivity, security/crypto), general libraries/applications, benchmarks, substantive coverage, community, and prior-art lists.
- **Out of scope:** the unrelated [`jkindrix/blood`](https://github.com/jkindrix/blood) research language and its ecosystem; unrelated projects merely named "blood"; empty/template repos; unchanged forks; mass-generated port series; thin SEO rewrites; entries copied from other awesome-blood lists without primary verification.

## Entry requirements (all must hold)

1. **Primary-source verification.** `verified: true` only if you opened the project's own repo/site (README, LICENSE, manifest, release page) and confirmed existence, description, license, and status there. Never verify from another awesome list, a blog roundup, or search snippets alone.
2. **Honest license.** Copy the SPDX identifier from the actual LICENSE file/declaration. No LICENSE file → `"license": "unknown"` (do not assume MIT, even for anomalyco repos). Non-OSI/source-available licenses must be flagged in `notes`.
3. **Blood-version evidence.** `blood_version` is the version the project itself states or pins (manifest `toolchain:`, README, lockfile, install script), copied as stated. No statement → `"unknown"`. Never infer from commit dates. Official `pkg/` packages track the compiler tag → `"unknown"` with that explained in `notes`.
4. **Attributed claims.** Performance/conformance/size numbers are the author's measurements: attribute them in `notes` with version/hardware/model conditions where stated. No unsupported superlatives in `description`.
5. **Distinctions that matter.** Databases: engine vs client vs interface vs layer vs extension vs admin tool in `subcategory`. AI: inference engine vs wrapper vs demo vs loader. Browsers: engine vs automation-over-upstream vs hybrid (e.g. V8). Security/crypto and anything on Blood's TLS: flag unaudited status in `notes`.
6. **One category each.** Pick the single best-fitting category; flagship-domain entries belong in their domain section even when official. Use `tags` for cross-cutting labels.

## JSON schema (`data/blood-lang.json`)

A JSON array of entry objects with exactly these keys:

```json
{
  "name": "example-project",
  "owner": "github-owner-or-author",
  "url": "https://github.com/owner/example-project",
  "description": "One or two sentences, own words, no hype.",
  "category": "databases-storage",
  "subcategory": "embedded-engine",
  "origin": "community",
  "status": "experimental",
  "license": "MIT",
  "blood_version": "0.0.25",
  "verified": true,
  "source_url": "https://github.com/owner/example-project",
  "verified_date": "2026-12-27",
  "tags": ["databases-storage", "sqlite"],
  "notes": "Provenance: what was checked where; claim attribution; audit/maturity caveats."
}
```

Controlled values:

- `category`: `official`, `learning`, `tooling`, `browsers-web`, `databases-storage`, `ai-ml`, `networking-servers`, `systems-wasm`, `games-graphics`, `desktop-productivity`, `security-crypto`, `first-party`, `community-libraries`, `applications`, `benchmarks`, `media`, `community`, `prior-art`
- `origin`: `official` (Anomaly/anomalyco), `community`, `third-party`
- `status`: `active`, `experimental`, `maintenance`, `archived`, `unknown` — remember `active` means actively developed, not mature; everything is days old.
- `license`: SPDX identifier/expression or `unknown`
- `blood_version`: stated/pinned version or `unknown`
- `verified`: boolean. Verified entries require `source_url` (primary source, HTTPS), `verified_date` (YYYY-MM-DD), and a provenance `notes`. Unverified entries must state the reason in `notes` and corroborate via `source_url`.
- `url` and `source_url`: HTTPS only, no shorteners, no duplicates. Same-name projects (e.g. the three `llama.blood` engines) must be disambiguated in `name` by owner.

Keep the file ordered by category (README section order), official entries first within a category, then alphabetical.

## README sync

Every JSON entry needs a matching bullet in its README section, and vice versa. Bullet format:

```markdown
- [example-project](https://github.com/owner/example-project) — Description. *(community · experimental · MIT · Blood 0.0.25)*
```

Update the section count `(N entries)`, the Contents counts, the header entry badge, and the methodology counts when totals change. CI enforces all of this.

## Status-change workflow

Renames, archival, license changes, dead links, version-pin updates, audit news: update the JSON entry (with fresh `verified_date` and provenance), the README bullet/counts if affected, and append a dated line to `docs/status-changes.md` with the primary source. Dead links are fixed or removed — never hidden via lychee excludes. Lychee excludes are only for domains observed to bot-block automated checks (domain-bare regexes in `.lychee.toml`).

## Local validation

CI (`.github/workflows/ci.yml`) validates the JSON schema/enums/duplicates/HTTPS/source requirements, the README↔JSON cross-check, section counts, and TOC anchors, then runs lychee on all Markdown. Run the same Python validation locally before pushing (extract the `run:` block from the workflow, or replicate its checks), and check internal links/anchors. Note local lychee results can differ from the GitHub runner; the runner is authoritative.

## What gets rejected

- Invented licenses, versions, star counts, or descriptions.
- Entries verified only via another awesome list or roundup.
- Unattributed benchmark/performance claims presented as fact.
- jkindrix/blood or unrelated "blood" projects.
- Dead links, or projects whose existence can't be confirmed on a primary source.
