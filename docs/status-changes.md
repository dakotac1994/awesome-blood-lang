# Status changes, renames & honesty log

Recorded during verification on 2026-12-27 (latest Blood then: v0.0.25). New changes should be appended with dates and primary sources; see the status-change workflow in [CONTRIBUTING.md](../CONTRIBUTING.md).

## Language / official

- **2026-12-22:** Blood goes public at v0.0.19 (repo created 2026-12-12). Near-daily 0.0.x releases follow; v0.0.25 on 2026-12-27. No backward compatibility before 1.0.
- **Windows** support is experimental throughout 0.x (binaries since v0.0.21).
- **Dead official links:** `blood-lang.org/docs`, `/guide`, `/sitemap.xml` → 404. Docs are in-repo / `blood guide`.
- **Stale official surfaces at check:** website changelog at v0.0.23 (latest v0.0.25); llms.txt examples pinned 0.0.19; Homebrew `blood.rb` formula pinned 0.0.19.
- **No LICENSE file:** `anomalyco/thorn`, `anomalyco/casket`, `anomalyco/thorn-packages` (license `unknown` in this list, not assumed MIT). `tree-sitter-blood` and `homebrew-tap` have no README.
- **blood-web** is labelled experimental/very early by Anomaly ("do not rely on it… may be removed without notice"); **bloodshot** targets Blood 0.0.23; **casket** is a prototype, "not a security boundary for hostile programs."
- **blood-benchmarks** pins compiler 0.0.19 and tags displayed v0.0.17 receipts exploratory/not bare-metal; headline claims should be read with that caveat.
- **Contributions:** outside PRs not taken; issues/Discord only. No Discussions/RFCs/blog at check.
- **Linguist:** `.blood` not yet detected (draft PR linguist#8427, 2026-12-23).

## Ecosystem

- **Three distinct `llama.blood` projects** (Heman10x-NGU, Traves-Theberge, elberacasa) — same name, different codebases; disambiguated by owner in this list. `Heman10x-NGU/blood.cpp` is a duplicate home of the first; canonical repo listed.
- **Two distinct `bloodlings` courses** (mcncl, matsilva) and **two `Blood Oath` projects** (komplexkonjugat verifier; baronunread auth library) — kept separate.
- **pgood = Aorta** (`eeeebbbbrrrr/pgood`); its README install URL (`eeeebbbbrrrr/aorta`) 404'd at check. Builds with its own pinned Blood fork.
- **License exceptions:** Hemoglobin GPL-3.0; ichor CC0-1.0; Fletch/Thirtyfour dual MIT OR Apache-2.0 per LICENSE files (GitHub API reports NOASSERTION); blood-warp/BloodJS-class projects without license files are `unknown`; source-available non-OSI entries (e.g. blood-kit APACHENC-1.0) were excluded at the curation cap and would be flagged if added.
- **Unaudited propagation:** official crypto/TLS warning applies to std.crypto, BLAKE3, pkg/bls|jwt|kzg|merkle|secp256k1|tls and anything built on them — including several flagship browsers, DB clients, and auth libraries, flagged per entry.
- **Prior-art proliferation:** ≥10 awesome-blood lists within two weeks of launch; curated (~167–397 claimed) vs auto-collected indexes (2,463–3,682 claimed). HOL and monikalnbo disclose sponsors/paid spots. This list copies none of them.
- **Absences recorded:** no Wikipedia page, Rosetta Code category, Exercism track, dedicated subreddit, newsletter, forum, official playground, official formatter, official Docker image, standalone Blood-native DB server, embeddings-model implementation, or office suite found at verification time.

## Exclusions log (summary)

jkindrix/blood ecosystem (unrelated language); mass-generated port series; thin SEO coverage; unlocatable "clot" ORM lead; 0–2-star flagship clones/forks; catalog-only repos; entries dropped only at the curation cap are a curated-head decision, not a quality verdict — the verified candidate pool was 353 unique URLs, curated to the entries in `data/blood-lang.json`.
