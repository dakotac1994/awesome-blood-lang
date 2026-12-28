# Ecosystem map

A domain-by-domain map of the Blood ecosystem as verified on 2026-12-27 (latest Blood: v0.0.25; first public release v0.0.19 on 2026-12-22). Counts match [`data/blood-lang.json`](../data/blood-lang.json) and the README sections. Everything is days-to-weeks old: `active` means actively developed, not mature.

## Flagship domains

### Browsers & web engines (12)
Strongest flagship domain after databases. Three from-scratch engines — Blood Browser (Context.dev, headless, CDP/WebDriver/MCP, pinned Blood 0.0.21, MIT), Hemoglobin (desktop+headless, GPL-3.0, 0.0.25), Vixen on blood-web (pure Blood, Apache-2.0, 0.0.25) — plus blood-web (embeddable engine workspace, official, experimental), Cyclops (hybrid: own rendering, V8 for JS), ichor (standalone JS engine), blood-pdf (HTML/CSS print rendering, no JS), html/bsoup (parsing/scraping), and automation over upstream browsers (Bloodwright, Thirtyfour — not engines). **Gap:** no standalone WebDriver *server* separate from the browsers; none security-audited.

### Databases & storage (16)
Official packages live in `anomalyco/blood` `pkg/`: engines bsqlite + kv, clients pg + redis, interface sql. Community: engines BloodDB, DuckBlood, sic (search); client mongo.blood; layers Spatter, bloodbORM, blood-pgkit; extension framework pgood/Aorta (builds with its own pinned Blood fork; its README install URL 404'd at check); admin GUI BloodQL; columnar arrow/parquet (official). **Gap:** no credible standalone Blood-native database *server* — embedded engines plus clients to Postgres/Redis/Mongo.

### AI inference & ML (18)
Three distinct `llama.blood` engines (Heman10x-NGU: Metal/CUDA, GGUF+Inkling, 0.0.22; Traves-Theberge: CPU/NVIDIA/browser, safe untrusted-model loading, 0.0.21; elberacasa: CPU/Wasm, grammar-guided + speculative decoding, 0.0.22), single-model engines (BloodLFM, qwen4-blood-spark, llm.blood), a Whisper engine (phonema), ML framework marrow, vector index hnsw, official gguf loader + grammar constrained decoding, AI-provider SDKs, and labelled demos (microGPT-Blood, BloodML). **Gap:** no embeddings-*model* implementation or training-at-scale framework; embedding generation is via external APIs/models.

### Networking & servers (10)
Official http/grpc/mcp/quic packages; community frameworks Vein, bxum, redweft, Artery; Bloodfrost LLM gateway (proxy, not inference); btorrent (pinned exactly 0.0.19). TLS termination inherits the unaudited warning.

### Systems, OS, embedded & WASM (10)
Compiler + stdlib, Blood OS, bloodywasm runtime, blood-esp embedded toolchain, Blood Native + Bone Native mobile frameworks, language implementations in Blood (php-blood, Spruce), Firefly software computer.

### Games, graphics & media (15)
Official audio/image/shader/gpu packages and Bloodshot film studio; engines Fletch, Pulse, Systole, b2d; games blooddoom, Bloodopolis, Marrow; Retina path tracer; mandelblood; bloodmotion HTML-to-video.

### Desktop, office & productivity (6)
Thinnest flagship domain: official `ui` package, pdf, Napkin Canvas, Bloodstream, DiskPulse, rook prompt. **Gap:** no credible office/productivity suite found.

### Security & cryptography (9)
Official crypto/jwt/secp256k1/tls packages — all unaudited per Anomaly — plus HOL Blood Scanner, Blood Oath auth ("Not for real users"), Blood Transfusion, blood-tls, bloodkey-rp2350 FIDO2 firmware (disposable test accounts only). See [evaluating-blood.md](evaluating-blood.md).

## Supporting layers

- **Official resources (7):** compiler repo, website, releases, installer, llms.txt, changelog (stale at v0.0.23 at check), security policy. No hosted docs/blog/RFCs/Discussions.
- **Learning (16):** official in-repo guides + agent skill + examples; community books (Complete Guide pinned 0.0.19; The Blood Book on 0.0.25), two distinct bloodlings courses, Blood by Example, cheatsheet, samples, hands-on tutorials.
- **Editor & developer tooling (30):** official `blood lsp`, tree-sitter mirror, TextMate/VS Code, Zed, Neovim; community VS Code/Emacs/IntelliJ, formatter bloodier, Nix packagings, CI actions, playgrounds, REPL, bindgen, registries (blood.supply third-party), Thorn/bpack/casket (official, written in Blood), blu (Luau runtime), TALOS (optimizing compiler). Gaps: no official formatter/Docker image; LSP feature gaps; Linguist unsupported.
- **First-party general (2) + community libraries general (6):** the `pkg/` index (91 packages) and general libraries/collections; domain packages/libraries live in flagship sections. Long tail: hundreds of tiny packages beyond this curated head.
- **Benchmarks (6), media (5), community (4), prior art (8):** official suites + independent audits with attributed claims; substantive coverage; Discord/issues/HN/X; at least ten awesome-blood lists exist, eight listed as prior art (nothing copied).

## Structural observations

- **Monorepo gravity:** stdlib, 91 `pkg/` packages, 24 `apps/` CLI tools, guides, and editor support all live in `anomalyco/blood`; only 13 anomalyco repos are Blood-relevant. First-party breadth is unusually large for a language days old.
- **No registry, git+tag distribution**, capability manifests (`caps`/`grants`), exact toolchain pins — version evidence per entry is essential, hence this list's `blood_version` field.
- **Agent-first positioning:** llms.txt, an official agent skill, MCP packages/SDKs, and browser MCP interfaces recur across domains; several flagship projects target agent automation explicitly.
- **License hygiene varies:** most community code is MIT/Apache-2.0; notable exceptions include Hemoglobin GPL-3.0, ichor CC0-1.0, source-available blood-kit (excluded at curation cap), and official Thorn/casket with no LICENSE file (`unknown` here).
