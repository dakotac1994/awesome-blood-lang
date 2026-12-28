# Glossary

Terms as used by Anomaly's Blood primary docs and this list. Not to be confused with the unrelated `jkindrix/blood` research language (algebraic-effect handlers, generational references, multiple dispatch, content addressing — none of those are Blood (Anomaly) features).

- **Blood (Anomaly)** — the subject of this list: `anomalyco/blood`, blood-lang.org. Systems language, native + WebAssembly, ownership without lifetimes/GC, typed effects/services, early pre-alpha.
- **Ownership checker** — compile-time checker enforcing one-writer-or-many-readers with origin-inferred views; no lifetime syntax, no hidden reference counting, copy via `.clone()`. Has known gaps; still accepts some unsafe programs.
- **Linear / affine types** — `linear` values must be consumed exactly once; other types are affine (at most once) unless copied.
- **`mut` / `move`** — parameter modes repeated at call sites; default parameters are read borrows.
- **Effects / services (`needs` / `fails` / `provide`)** — functions declare services used and error types possible; `provide { Layer }` wires implementations at roots (main/tests) for substitution. A service/capability system, not resumable algebraic-effect handlers.
- **Contracts (`requires` / `ensures`)** — runtime-checked pre/postconditions. Not proofs.
- **Constrained aliases** — refinement-style types (`type Percent = u64 where self <= 100`) that trap on violation; `.check()` returns `Option`.
- **`@derive`** — code-generation attribute (JSON, CLI, HTTP, SQL rows, …).
- **Dot paths / no imports** — `p.thing` naming with prelude names (`Vec`, `Option`, `Map`); `namespace a.b` per file section; never `::`.
- **`package.blood` / `workspace.blood`** — package/workspace manifests; literal `Package { name, version, caps, deps, toolchain }`.
- **`caps` / grants** — capability limits declared in manifests; consumers must paste grants.
- **`blood pkg add`** — fetch first-party packages at the compiler tag, or third-party `github:owner/repo@vX.Y.Z`. No central registry.
- **`blood guide`** — offline documentation shipped with the toolchain (no hosted docs site).
- **`blood lsp`** — built-in language server (errors/hover/definition/symbols/folding; no completion/rename/references yet).
- **`pkg/` / `apps/` / `std/`** — in-repo first-party packages (91 at verification), CLI tools (24), and standard library in `anomalyco/blood`.
- **Thorn** — Anomaly's general CLI-tool package manager/build system written in Blood. Not Blood's library registry.
- **Engine vs client vs interface (databases)** — engine = stores/queries data itself (bsqlite, kv, BloodDB); client = talks to an external server (pg, redis, mongo.blood); interface = abstraction layer over engines/clients (sql). Recorded in entry subcategories.
- **Inference engine vs demo (AI)** — engine = loads models and generates (the three llama.blood projects); demo/experiment = teaching-scale implementations (microGPT-Blood, BloodML); loader = format parsing only (official gguf).
- **Verified (this list)** — entry checked against its primary repo/site on the recorded date, with provenance in `notes`. Unverified entries state why (e.g. x.com/Discord not extractable in the research environment, corroborated secondarily).
- **`blood_version` (this list)** — version the project itself states/pins, else `unknown`. Never inferred.
- **Status (this list)** — `active` = recently pushed/developed (not mature — everything is days old); `experimental` = author-labelled alpha/early or very young; `maintenance`/`archived`/`unknown` as observed.
