# Awesome Blood Lang

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Entries](https://img.shields.io/badge/entries-231-blue)](data/blood-lang.json)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A curated, provenance-checked list of the **Blood programming language** ecosystem: official resources, learning material, editor tooling, and flagship application domains — **browsers & web engines, databases & storage, AI inference & ML**, networking, systems/WASM, games/graphics, desktop, and security/crypto — plus benchmarks, coverage, community, and prior-art lists.

> **Which Blood?** This list covers **Anomaly's Blood** ([anomalyco/blood](https://github.com/anomalyco/blood), [blood-lang.org](https://blood-lang.org)) — a systems language compiling to native code and WebAssembly, with compile-time ownership checking, no garbage collector, and no lifetime parameters. It is **not** [`jkindrix/blood`](https://github.com/jkindrix/blood), an unrelated one-person research compiler (Koka-style algebraic effects, Vale generational references, Julia multiple dispatch, Unison content addressing; pre-release, no version tag), which is excluded throughout. Snippets with `deep handler`/`resume` are that project, not this one.
>
> ⚠️ **Pre-alpha warning (Anomaly's own words):** "Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0. The ownership checker has known gaps. The cryptography and TLS are unaudited. Do not use them in production." SECURITY.md adds the checker "still accepts some unsafe programs," contracts "are not proofs," and Windows is experimental throughout 0.x. Everything below is days-to-weeks old; treat `active` as "actively developed," never "mature." See [docs/evaluating-blood.md](docs/evaluating-blood.md).
>
> **Methodology & honesty policy:** 231 entries (63 official · 157 community · 11 third-party), each checked against its primary repo/site on 2026-12-27/28 (additions through 2027-01-01) - **230/231 verified**; the 1 unverified entry carries a stated reason in the JSON. Machine-readable data with per-entry provenance, license, status, and stated/pinned Blood version lives in [`data/blood-lang.json`](data/blood-lang.json). Existing awesome-blood lists were used as discovery leads only; no text or selections were copied. Benchmark and performance claims are attributed to their authors, never presented as fact. Licenses are copied from actual LICENSE files/declarations (`unknown` where none exists, e.g. several official repos, e.g. Thorn, have no LICENSE file).

## Contents

- [Official Resources](#official-resources) — 7 entries
- [Learning & Documentation](#learning--documentation) — 16 entries
- [Editor & Developer Tooling](#editor--developer-tooling) - 38 entries
- [Browsers & Web Engines](#browsers--web-engines) — 13 entries
- [Databases & Storage](#databases--storage) - 20 entries
- [AI Inference & ML](#ai-inference--ml) - 25 entries
- [Networking & Servers](#networking--servers) — 13 entries
- [Systems, OS, Embedded & WebAssembly](#systems-os-embedded--webassembly) — 11 entries
- [Games, Graphics & Media](#games-graphics--media) - 25 entries
- [Desktop, Office & Productivity](#desktop-office--productivity) - 19 entries
- [Security & Cryptography](#security--cryptography) — 9 entries
- [First-Party Packages (General)](#first-party-packages-general) — 4 entries
- [Community Libraries (General)](#community-libraries-general) — 8 entries
- [Rust to Blood Ports and Replacements](#rust-to-blood-ports-and-replacements) — index
- [Benchmarks & Performance Audits](#benchmarks--performance-audits) — 6 entries
- [Articles, Videos & Coverage](#articles-videos--coverage) — 5 entries
- [Community](#community) — 4 entries
- [Prior-Art Awesome Lists](#prior-art-awesome-lists) — 8 entries
- [Notable exclusions](#notable-exclusions)
- [Related](#related)
- [Contributing](#contributing)

New here? Start with [docs/getting-started.md](docs/getting-started.md) (install, first program, editor setup), [docs/evaluating-blood.md](docs/evaluating-blood.md) (production-risk guidance), [docs/ecosystem-map.md](docs/ecosystem-map.md) (domain-by-domain map and gaps), [docs/versioning-and-compatibility.md](docs/versioning-and-compatibility.md) (0.0.x churn and version pins), the [glossary](docs/glossary.md), [status-changes](docs/status-changes.md), and [rust-to-blood](docs/rust-to-blood.md) (Rust ports/replacements index) (renames, stale links, license gotchas).

## Official Resources

The compiler, website, releases, installer, and security policy from Anomaly. Blood went public with v0.0.19 on 2026-12-22; the latest release at verification time was **v0.0.25 (2026-12-27)**. There is no separate Blood org, hosted docs site, blog, or RFC process — docs ship in-repo and via `blood guide`. (7 entries)

- [Blood](https://github.com/anomalyco/blood) — Main repository: self-hosting compiler, standard library, first-party packages, CLI tools, editor support, docs and site for the Blood language, which compiles to native code and WebAssembly. *(official · active · MIT · Blood 0.0.25 (latest release))*
- [Blood changelog (website)](https://blood-lang.org/changelog) — Website changelog generated from archived release notes in releases/, with breaking changes and checksums. *(official · maintenance · MIT)*
- [Blood install script](https://blood-lang.org/install.sh) — Official shell installer referenced by the README get-started commands for macOS/Linux. *(official · active · MIT)*
- [Blood llms.txt](https://blood-lang.org/llms.txt) — Machine-readable summary for coding agents: install pointer, editor/LSP pointers, skill pointer and checked examples. *(official · active · MIT)*
- [Blood releases](https://github.com/anomalyco/blood/releases) — GitHub releases with compiler archives for macOS arm64, Linux x86_64/arm64 and Windows x86_64, plus checksums and upgrade notes. *(official · active · MIT · Blood v0.0.25 published 2026-12-27T06:47Z)*
- [Blood security policy](https://github.com/anomalyco/blood/blob/HEAD/.github/SECURITY.md) — Security policy: private reporting, scope, known ownership-checker gaps, unaudited crypto/TLS list and production warnings. *(official · active · MIT)*
- [Blood website](https://blood-lang.org/) — Official site presenting the language, install command, examples and links to GitHub, Discord, changelog and llms.txt. *(official · active · MIT)*

## Learning & Documentation

Official guides first, then community books, exercise courses, and hands-on tutorials. Note the Blood version each resource targets — most launch-week material pins 0.0.19–0.0.22 and may already drift from v0.0.25. (16 entries)

- [Blood agent skill](https://github.com/anomalyco/blood/blob/HEAD/skills/blood/SKILL.md) — Instructions for coding agents working in Blood, with checked examples and references; README offers an agent setup prompt pointing here. *(official · active · MIT)*
- [Blood examples](https://github.com/anomalyco/blood/blob/HEAD/examples/README.md) — Example index: starter programs in the skill folder plus standalone C library/host interop, EasyRacer structured-concurrency scenarios and an LLM gateway. *(official · active · MIT)*
- [Blood guide: effects](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/effects.md) — Typed effects and errors: needs/fails/provide service layers, try/catch, ?/??, defer/errdefer. *(official · active · MIT)*
- [Blood guide: ownership](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/ownership.md) — Borrows, mut/move at call sites, linear types, 24-byte buffers, views and the clone ladder; ownership without lifetime syntax. *(official · active · MIT)*
- [Blood guide: packages](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/packages.md) — package.blood/workspace.blood manifests, capabilities (caps/grants), blood pkg, toolchain pinning and the first-party package list; no central registry. *(official · active · MIT)*
- [Blood guide: upgrading](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/upgrading.md) — blood update, toolchain switching, UPGRADE.md/api-diff.txt, pkg update, rewrite passes and lint --fix. *(official · active · MIT)*
- [Blood guides (blood guide)](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) — Short offline reference cards shipped with the toolchain; blood guide prints a start card, blood guide std lists std signatures, blood guide <topic> prints a topic card. *(official · active · MIT)*
- [Blood on Windows guide](https://github.com/anomalyco/blood/blob/HEAD/docs/windows-bootstrap.md) — Building/bootstrapping Blood on Windows; Windows support is experimental throughout 0.x. *(official · experimental · MIT)*
- [Blood by Example](https://github.com/Auhely/blood-by-example) — Forty runnable lessons with tests and challenges in English and Spanish, from first programs to advanced types, services, networking and verification. *(community · active · MIT · Blood 0.0.23)*
- [Blood cheatsheet (Dec 2026)](https://devhints.io/blood) — Dense single-page cheatsheet for install, daily commands, syntax, ownership, effects, testing, concurrency and packages, linking each section to official guides. *(third-party · active · unknown)*
- [Blood, hands-on: Anomaly's agent-first systems language, tested end to end](https://aifrontierpost.com/articles/blood-language-anomaly-hands-on-tutorial/) — Step-by-step hands-on tutorial installing Blood and building a program through effects/service swapping, a shrinking property test, structured concurrency, lint and a release binary, with real command output. *(third-party · active · unknown · Blood 0.0.22)*
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) — Six small programs each written in Blood, TypeScript and Rust with matching structure, so TypeScript/Rust developers can read Blood beside a known language. *(community · active · MIT · Blood 0.0.19)*
- [Blood: The Complete Guide](https://grant-might.github.io/blood-book/) — Community guidebook (198-page free PDF, 16 chapters) covering ownership, typed effects, concurrency, verification, UI and WebAssembly, with runnable examples tested on the stated release. *(community · active · unknown · Blood 0.0.19)*
- [Bloodlings (matsilva)](https://github.com/matsilva/bloodlings) — Separate Rustlings-style course of 117 exercises in 24 modules with watch-mode runner and diagnostic cards, adapted from the in-browser Bloodletter course. *(community · active · MIT · Blood 0.0.19)*
- [Bloodlings (mcncl)](https://github.com/mcncl/bloodlings) — Rustlings/Ziglings-style course of 69 small broken programs to fix, from basics to whole projects, with a watch runner, hints and solutions; also editable online. *(community · active · MIT · Blood 0.0.24)*
- [The Blood Book](https://blood-lang-book.netlify.app/) — Unofficial online book teaching Blood from a first program through ownership, services, systems work, model checking and per-package guides, with examples that run in the browser. *(community · active · unknown · Blood 0.0.25)*

## Editor & Developer Tooling

Language servers, editor extensions, tree-sitter/TextMate grammars, formatters, package registries, CI actions, playgrounds, and compiler-adjacent tools. Gaps at verification time: no official formatter (`blood fmt` unimplemented; `bloodier` is community), the official LSP has no completion/rename/references yet, no official Docker image, and GitHub Linguist does not detect `.blood` yet (draft PR linguist#8427). (38 entries)

- [Anomaly Homebrew tap](https://github.com/anomalyco/homebrew-tap) — Homebrew tap with formulae for blood and Blood-written tools (bgrep, bfd, bjq, bloodshot, casket, thorn and more). *(official · active · unknown · Blood blood formula pinned 0.0.19 at check)*
- [Blood editor support](https://github.com/anomalyco/blood/blob/HEAD/editors/README.md) — Editor setup for VS Code/Cursor/Windsurf/VSCodium, Zed, Neovim and Sublime Text; blood lsp is the language server (errors, hover, definition, symbols, folding; no completion/rename/references yet). *(official · active · MIT)*
- [blood lsp](https://github.com/anomalyco/blood/tree/HEAD/editors) — The compiler's built-in language server: live diagnostics, hover, go-to-definition, document/workspace symbols and folding over stdio. Completion, rename and find-references are not implemented yet. *(official · active · MIT)*
- [Blood Neovim plugin (official)](https://github.com/anomalyco/blood/tree/HEAD/editors/nvim) — Official Neovim filetype detection, indentation, Tree-sitter queries and setup instructions for nvim-treesitter plus the blood lsp language server. *(official · active · MIT)*
- [Blood Zed extension (official)](https://github.com/anomalyco/blood/tree/HEAD/editors/zed) — Official Zed extension providing Tree-sitter highlighting, bracket/comment rules, indentation and outline; language-server wiring is planned, not shipped. *(official · active · MIT)*
- [blood-textmate](https://github.com/anomalyco/blood-textmate) — Standalone mirror of the TextMate grammar (source.blood) and VS Code extension for Blood highlighting in VS Code, Cursor, Windsurf and VSCodium; no LSP wiring yet. *(official · active · MIT)*
- [bpack](https://github.com/anomalyco/bpack) — Builds Linux OCI container images from Dockerfiles in Blood without Docker, BuildKit or a daemon; also usable as a Blood OCI library. *(official · experimental · MIT)*
- [casket](https://github.com/anomalyco/casket) — Native build isolation library and executable for Linux, macOS and Windows x64, written in Blood; a prototype for isolating build dependencies, explicitly not a security boundary for hostile programs. *(official · experimental · unknown · Blood use Blood 0.0.23)*
- [Thorn](https://github.com/anomalyco/thorn) — Package manager and build system written in Blood by Anomaly, using JavaScript recipes: installs versioned CLI tools in immutable directories, pins project toolchains via thorn.lock (used to pin Blood versions), builds in a sandbox and can be embedded in Blood applications. *(official · active · unknown)*
- [thorn-packages](https://github.com/anomalyco/thorn-packages) — Default package registry/recipes for Thorn: one directory per package with JavaScript build recipes and a generated index. *(official · active · unknown)*
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) — Generated Tree-sitter parser mirror for Blood (grammar, queries, parser.c ABI 15) so editors such as Zed and Neovim can compile the parser directly. *(official · active · MIT)*
- [Blood in the browser / Try Blood](https://github.com/blood-school/blood-in-the-browser) — Unofficial playground that compiles Blood's own checker and test runner to WebAssembly, so a web page checks programs and runs tests (including property tests) with no server and nothing leaving the device; stdlib only, no files/network. *(community · active · MIT · Blood 0.0.25)*
- [Blood Lang Tools (r5n)](https://github.com/r5n-labs/vscode-extensions/tree/HEAD/extensions/vscode-blood) — Unofficial VS Code extension with quick-fix diagnostics, types, completion, navigation, rename, debugging, simulated tests, lint, tasks and snippets; needs Blood 0.0.20+ and a trusted workspace, and notes Blood has no formatter yet. *(community · active · MIT · Blood 0.0.20+)*
- [Blood Oath](https://github.com/komplexkonjugat/blood-oath) — Experimental verifier that tries to prove Blood functions keep their contracts on every permitted input, or produces a breaking input; proofs cover compiled IR, with lowering/codegen outside the proof. *(community · active · MIT · Blood 0.0.25)*
- [Blood Playground (39sho)](https://github.com/39sho/blood-playground) — Browser playground that boots a whole Debian Linux via unkernel (Linux compiled to WebAssembly) and runs the real Blood 0.0.19 compiler in it, so programs and tests run with output. *(community · experimental · unknown · Blood 0.0.19)*
- [Blood Supply registry](https://blood.supply/registry/) — Third-party hosted package registry and app-deployment service for Blood: browse/search community and first-party packages, publish tagged GitHub releases for indexing, and deploy Artery apps to *.blood.farm; source stays on GitHub and installs go through Blood's native package manager. *(third-party · active · unknown · Blood 0.0.19)*
- [blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen) — Generates Blood FFI bindings from C headers and verifies struct layouts and calls against the C originals. *(community · active · MIT · Blood 0.0.25)*
- [blood-contrib](https://github.com/yuseferi/blood-contrib) — Community package collection (starting with Dockerfile and INI parsers) with shared tests, CI and releases, accepting outside contributions. *(community · experimental · MIT · Blood 0.0.23)*
- [blood-lsp (conikeec)](https://github.com/conikeec/blood-lsp) — Hybrid LSP 3.17 server in Rust that proxies the compiler's blood lsp and adds editor features the official server lacks, shipped with VS Code and Zed extensions that can switch to native blood lsp mode. *(community · experimental · MIT · Blood 0.0.19+)*
- [blood-nix (grisetio)](https://github.com/grisetio/blood-nix) — Hermetic Nix packages, Home Manager/NixOS modules, templates and an offline builder for Blood, including packaged Neovim, VS Code and Zed editor support. *(community · active · MIT · Blood 0.0.25)*
- [blood-repl](https://github.com/MoviaQ/blood-repl) — Interactive read-eval-print loop for the Blood language. *(community · experimental · MIT · Blood 0.0.19)*
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) — Emacs Tree-sitter major mode for Blood with Eglot language-server wiring and toolchain commands for check/build/test workflows. *(community · active · MIT · Blood 0.0.25)*
- [bloodier](https://github.com/onurceri/bloodier) — Unofficial Blood code formatter with Test Explorer and VS Code support; formats files, selections or changed lines using Blood's Tree-sitter grammar and Prettier's printer, re-reading its own output before writing, and works without the compiler. *(community · active · MIT · Blood 0.0.19)*
- [BloodJS](https://github.com/aperturerobotics/BloodJS) — JavaScript engine in pure Blood running untrusted JS in a bounded VM with zero ambient access, host functions and snapshots. *(community · experimental · unknown)*
- [bloodup](https://github.com/gonzalogjuka/bloodup) — Windows tool to install and switch between Blood compiler versions. *(community · active · MIT · Blood 0.0.23)*
- [blu](https://github.com/cortesi/blu) — Embeddable Luau runtime written in Blood: lexer/parser, type checker, bytecode compiler and VM with coroutines and GC, running natively and in the browser via WebAssembly. *(community · active · MIT)*
- [ij-blood](https://github.com/jonnyzzz/ij-blood) — Unofficial Blood language plugin for IntelliJ IDEA, Android Studio and other IntelliJ-based IDEs. *(community · active · Apache-2.0 · Blood 0.0.23)*
- [pyblood](https://github.com/kkollsga/pyblood) — Build/bind/package Blood libraries for Python: PEP 517/660 backend, ctypes and abi3 binding generation, PyO3-style workflow. *(community · experimental · MIT · Blood 0.0.25)*
- [setup-blood (acifani)](https://github.com/acifani/setup-blood) — GitHub Action that installs a pinned Blood release (from the workflow or the project's toolchain field), verifies checksums, caches fetched packages and annotates compiler/test failures; works on Linux, macOS and Windows runners. *(community · active · MIT · Blood 0.0.23)*
- [TALOS](https://github.com/Neky777/talos) — Optimizing compiler for Blood on Apple silicon: LLVM IR transformations, profile-guided optimization, native executables and static libraries. *(community · experimental · Apache-2.0 · Blood 0.0.23)*

- [blood-anything](https://github.com/vincentkoc/blood-anything) — Migration tool and agent skill that ports functions and small CLIs from Python, JS/TS, Ruby, Go, Rust, C and Bash to Blood, compiling the port and diffing behavior on the same inputs before switching callers. *(community · active · MIT · Blood 0.0.19 (README badge))*
- [paint2blood](https://github.com/haalp/paint2blood) — Porting tool written in Blood that auto-ports Rust (regex, chrono, image, TheAlgorithms) plus Python/Go/TypeScript code, claiming 3,451 of 4,077 Rust functions ported. *(community · experimental · MIT · Blood 0.0.25)*
- [kron](https://github.com/samuellawrentz/kron) — Cron scheduler with run history and alerts, rewritten in Blood from the author's Rust v0.6.2; Rust files removed, passes the old Rust CLI test suite (28/28 claimed), English-to-cron feature dropped. *(community · active · MIT · Blood 0.0.25)*
- [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) — From-scratch Blood rewrite of uv (Astral's Rust Python package/project manager): 37,839 LOC, full CLI parity surface claimed, 147/147 acceptance checks against uv 0.13.6 claimed, upstream still much faster on lock/install paths. *(community · experimental · unknown · Blood 0.0.20)*
- [bdiff](https://github.com/smrdotgg/bdiff) — Fast diff in pure Blood that can take the place of GNU diff: all its options and output formats, checked byte for byte, so scripts, `patch`, `sdiff`, `diff3` and editors work unchanged; author benchmarks claim large speed/memory wins over GNU diff — author's measurements, not endorsed. *(community · active · MIT)*
- [Blood Code](https://github.com/osblood/blood_code) - Native IDE workbench and coding workspace server in Blood for repositories, files, diffs, jobs, and skills. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Doc Generator](https://github.com/osblood/blood_doc_generator) - Pure-Blood technical documentation compiler and native book reader generating PDF, ebook, HTML, and Markdown books from .collection_docs folders. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Foundry](https://github.com/osblood/blood_foundry) - Local SQLite-backed code repository host, issue tracker, and sync server with native UI in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
## Browsers & Web Engines

Flagship domain. Three from-scratch engines (Blood Browser, Hemoglobin, Vixen on blood-web), one hybrid using V8 for JavaScript (Cyclops), a standalone JS engine (ichor), and automation layers over upstream browsers (Bloodwright, Thirtyfour — explicitly not engines). **None of these has had a security audit**; authors say so themselves. Performance/conformance numbers in entry notes are author-reported, not re-run. (13 entries)

- [html](https://github.com/anomalyco/blood/tree/HEAD/pkg/html) — Entities and escaping. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [Blood Browser](https://github.com/context-dot-dev/blood-browser) — Headless browser written from scratch in Blood for scraping and automation: its own HTML/CSS/layout/paint/JavaScript engines in one ~26 MB binary, returning HTML/Markdown/text/links/JSON/screenshots/PDFs, with CDP (Playwright/Puppeteer), WebDriver (Selenium), HTTP and built-in MCP interfaces. *(community · active · MIT · Blood 0.0.21)*
- [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) — HTML/CSS-to-PDF engine written in Blood and shipped as a ~0.33 MB WebAssembly module for Cloudflare Workers, Node, Deno, Bun and browsers — print layout (flex/grid/tables/@page), tagged PDF/PDF-A, encryption and signatures, with no browser and no JavaScript execution. *(community · experimental · MIT · Blood 0.0.23)*
- [blood-web](https://github.com/adonm/blood-web) — Modular pure-Blood web-platform engine workspace (10 packages): HTML5, CSS, layout, paint, ES2025 JavaScript with DOM/Web APIs, WebIDL, origin storage, multi-process IPC and an embeddable headless browser engine; zero unsafe, zero FFI. *(community · experimental · Apache-2.0 · Blood 0.0.22)*
- [Bloodwright](https://github.com/Thimorrow/bloodwright) — Experimental browser-automation driver and test runner in Blood with partial Playwright compatibility: drives real Chromium, Firefox and WebKit builds for TypeScript test suites and AI agents (MCP/agent protocol), with isolated contexts. *(community · experimental · Apache-2.0 · Blood 0.0.24)*
- [bsoup](https://github.com/dallas-ng/bsoup) — Beautiful Soup-style HTML/XML parser that searches, edits and re-emits broken markup, including RSS/Atom feeds. *(community · experimental · MIT · Blood 0.0.25)*
- [Cyclops](https://github.com/jimnguyendev/cyclops) — Headless browser for AI agents written from scratch in Blood (own HTML/CSS/layout/paint; V8 runs page scripts), returning page text/screenshots so agents can see the page; no Chromium. *(community · experimental · MIT)*
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) — Desktop and headless web browser built from scratch in Blood (HTML/CSS/layout/fonts/painting/JavaScript/WebAssembly/video/network/window all its own, ~33 MB), designed so a human and an AI agent can share the same signed-in tab via MCP with per-tab, per-site consent. *(community · active · GPL-3.0 · Blood 0.0.25)*
- [ichor](https://github.com/terror/ichor) — JavaScript engine written in pure Blood with a JIT compiling hot code to machine code on ARM64 and x86-64, a browser playground, and standalone release binaries for macOS/Linux/Windows. *(community · active · CC0-1.0 · Blood 0.0.19)*
- [Necronomicon](https://github.com/sxnzs/necronomicon) — Pure-Blood, zero-JavaScript website and toolchain that finds, ranks and compares projects written in Blood, updated every six hours and also shipped as a Docker image. *(community · active · MIT · Blood 0.0.24)*
- [Thirtyfour for Blood](https://github.com/stevepryde/thirtyfour-blood) — W3C WebDriver Classic, CDP and WebDriver BiDi client library and CLI for Blood (port of the Rust thirtyfour crate), with auto-managed browser drivers and a direct-Chrome CDP backend needing no chromedriver. *(community · experimental · MIT OR Apache-2.0 · Blood 0.0.25)*
- [Vixen](https://github.com/adonm/vixen) — Minimal multi-process web browser written 100% in Blood on the blood-web packages: pure-Blood HTML5/CSS/layout/ES2025 VM/OpenType rasterizer/Wayland compositor, capability-gated tab processes, linking only libc/libm on Linux. *(community · experimental · Apache-2.0 · Blood 0.0.25)*

- [firecrawl-blood (fcb)](https://github.com/kllymx/firecrawl-blood) — Partial Blood rewrite of Firecrawl Local (Rust CLI): scrape/crawl/map/serve implemented, no JS rendering, PDF or search; author calls it a personal experiment. *(community · experimental · AGPL-3.0)*
## Databases & Storage

Flagship domain. Subcategories distinguish **engines** (bsqlite, kv, BloodDB, DuckBlood, sic), **clients** (pg, redis, mongo.blood), **interfaces** (sql), **layers** (Spatter, bloodbORM, blood-pgkit), **extensions** (pgood/Aorta), and **admin tools** (BloodQL). Official packages live in `anomalyco/blood` under `pkg/`, not separate repos. No credible standalone Blood-native database *server* was found; engines are embedded; networked database servers are Postgres/Redis/Mongo accessed via clients; Kooler (below) is a standalone Blood-native S3 object-storage server. (20 entries)

- [arrow](https://github.com/anomalyco/blood/tree/HEAD/pkg/arrow) — Apache Arrow arrays, record batches, compute kernels and IPC files. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [bsqlite (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/bsqlite) — Pure-Blood SQLite 3 engine: reader, transaction engine and WAL writer that reads real databases and uncheckpointed WAL frames, runs SQL scripts, edits B-trees page by page and publishes via rollback journals or WAL; includes a CLI and C/Wasm bindings (bsqlite.cabi). *(official · active · MIT)*
- [kv (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/kv) — Embedded LSM key-value store engine in pure Blood: checksummed WAL, memtable, immutable SST tables with WiscKey blobs and Bloom filters, atomic manifest; no C, no FFI, no unsafe. *(official · active · MIT)*
- [parquet](https://github.com/anomalyco/blood/tree/HEAD/pkg/parquet) — Reads Apache Parquet files. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [pg (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/pg) — PostgreSQL v3.0 wire-protocol client in Blood: SCRAM-SHA-256 auth, prepared statements, pipelining, COPY, transactions/savepoints, LISTEN/NOTIFY and optional TLS 1.3 upgrades. *(official · active · MIT)*
- [redis (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/redis) — Pure-Blood RESP2/RESP3 codec and Redis client with optional TLS 1.3 (rediss://); zero unsafe, zero C FFI. *(official · experimental · MIT)*
- [sql (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/sql) — Blood's SQL interface layer: write a query once, decode rows into structs with @derive(sql.Row), and run on SQLite (sql.sqlite over bsqlite) or PostgreSQL (sql.pg over pg) by choosing the provided database layer. *(official · active · MIT)*
- [blood-fts](https://github.com/ygxio/blood-fts) — Local full-text search engine in Blood: single-file mmap index, BM25/phrase/prefix/boolean queries, stemming, batch updates with crash recovery; benchmarked vs SQLite FTS5, author concedes speedup is mostly design, format pre-release. *(community · experimental · MIT · Blood 0.0.25)*
- [blood-pgkit](https://github.com/ericfode/blood-pgkit) — PostgreSQL toolkit for Blood on top of the official pg client: local sockets, session options, typed tables, schema checks, connection pooling, LISTEN, code generation from schemas and throwaway test databases. *(community · experimental · MIT · Blood 0.0.19)*
- [bloodbORM](https://github.com/pabloprx/bloodborm) — SQLite schema migrations derived from Blood struct changes ('change the struct, get the migration'), written in Blood including the SQLite engine it runs on (bsqlite). *(community · experimental · MIT · Blood 0.0.22)*
- [BloodDB](https://github.com/0xkernveil/BloodDB) — Single-file embedded versioned database in Blood ('Git for local data and AI-agent memory'): branches, diffs, three-way merge, exact SIMD vector search, CLI and WebAssembly build. *(community · active · MIT · Blood 0.0.23)*
- [BloodQL](https://github.com/UrosNikolic/bloodql) — Open-source desktop database GUI written in Blood for PostgreSQL, MySQL, SQL Server, SQLite and ClickHouse on macOS/Linux, with schema browsing, million-row grid scrolling, SQL dashboards and MCP agent access with approval before writes. *(community · active · MIT)*
- [DuckBlood](https://github.com/adonm/duckblood) — Vectorized columnar SQL OLAP and geospatial engine written 100% in Blood in the style of DuckDB: SIMD execution, Parquet/CSV/JSON/Arrow, Iceberg/DuckLake, S3 object caching, BM25 full-text, C ABI and Go bindings, and an HTTP server speaking DuckDB Quack/Chargewire protocols. *(community · experimental · Apache-2.0 · Blood 0.0.25)*
- [Kooler](https://github.com/kool-dev/kooler) — S3-compatible object storage server written in Blood for self-hosting: single-node or three-node Raft cluster with automatic failover, SQLite-backed metadata, built-in console, presigned URLs, per-bucket access keys and Prometheus/Grafana monitoring; Docker/Compose/Kubernetes deploys, pre-production warning in README. *(community · experimental · MIT)*
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) — MongoDB driver for Blood: pooled client shared across tasks, BSON documents or direct struct decoding, tested against MongoDB 7.0 standalone and replica sets. *(community · experimental · MIT · Blood 0.0.25)*
- [pgood (Aorta)](https://github.com/eeeebbbbrrrr/pgood) — Framework and dev environment for writing PostgreSQL extensions in Blood (project name Aorta, aiming to be Blood's pgrx): annotate Blood functions/types/triggers and it generates the extension SQL and bindings learned from Postgres's own source; supports Postgres 15-19. *(community · experimental · PostgreSQL)*
- [sic](https://github.com/sickerine/sic) — Experimental search engine written from scratch in Blood aiming at Meilisearch API compatibility: full-text (BM25), vector and hybrid search in one engine. *(community · experimental · MIT)*
- [Spatter](https://github.com/rvcas/spatter) — Typed, Drizzle-style SQL query builder for Blood built over the official sql service: define tables once with a dialect derive, then write dialect-generic queries with typed columns/projections and compile-time dialect checks (SQLite/PostgreSQL/MySQL topics). *(community · active · MIT)*

- [Blood DB](https://github.com/osblood/blood_db) - Encrypted keys, streams, graphs, ontologies, and vectors database service written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Indexer](https://github.com/osblood/blood_indexer) - Full-text search indexing engine and RPC service written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
## AI Inference & ML

Flagship domain. Three distinct projects share the name `llama.blood` (Heman10x-NGU, Traves-Theberge, elberacasa), disambiguated by owner below; they are not forks of one another as far as their repos show. Demos/experiments (microGPT-Blood, BloodML) and loaders (official gguf) are labelled as such, distinct from full inference engines. All tok/s and speedup figures are author-reported under the conditions recorded in the JSON notes. (25 entries)

- [gguf (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/gguf) — Pure-Blood zero-copy GGUF v2/v3 header, metadata and tensor-table validator/reader with bounds/overflow-checked parsing and zero-allocation inspection. *(official · experimental · MIT)*
- [grammar (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/grammar) — Pure-Blood constrained-decoding engine for LLM output (JSON Schema, regex, EBNF, structural tags) with a C11 shared-library ABI for embedding in other runtimes. *(official · active · MIT)*
- [aiconnect.blood](https://github.com/calionauta/aiconnect.blood) — Typed LLM SDK with streaming, compile-time JSON Schema, tool loops and middleware across six providers including Ollama. *(community · experimental · MIT · Blood 0.0.25)*
- [Bloodborne](https://github.com/sxnzs/bloodborne) — Terminal coding agent written in Blood, forked from the Pi agent and compatible with its profiles and sessions, shipped as one binary. *(community · active · MIT · Blood 0.0.24)*
- [bloodgate](https://github.com/Heman10x-NGU/bloodgate) — LiteLLM-compatible LLM gateway in Blood as one 1.5 MB binary: LiteLLM config, OpenAI/Anthropic APIs, virtual keys/budgets, fallbacks/circuit breaker, compiler-enforced no filesystem/process/FFI; author bench vs LiteLLM Python, macOS-measured, unaudited-TLS warning explicit. *(community · experimental · MIT · Blood 0.0.22)*
- [BloodLFM](https://github.com/shanmukh05/BloodLFM) — From-scratch zero-unsafe inference engine for LiquidAI LFM3-1.7B in pure Blood (BPE tokenizer, HTTP server, interactive UI) shipped as a single ~2.8 MB ARM64 binary. *(community · experimental · MIT · Blood 0.0.22)*
- [BloodML](https://github.com/wundervaflja/bloodml) — Experiment serving a tiny (4,192-parameter) microGPT name generator from Blood+Metal on Apple Silicon, running a whole greedy completion in one GPU dispatch with one readback, over local HTTP. *(community · experimental · MIT · Blood 0.0.22)*
- [hnsw (superintelligenceco)](https://github.com/superintelligenceco/hnsw) — SIMD-accelerated HNSW approximate-nearest-neighbor vector index in pure Blood for embeddings/RAG/semantic search, with SQ8 quantization, zero-allocation query path and MemFs-tested persistence. *(community · experimental · MIT · Blood 0.0.19)*
- [llama.blood (elberacasa)](https://github.com/elberacasa/llama.blood) — Zero-unsafe GGUF LLM inference engine in pure Blood with a compact transformer, grammar-guided sparse decoding, speculative decoding and a ~143.5 KiB zero-import WebAssembly runtime with a browser playground. *(community · experimental · MIT · Blood 0.0.22)*
- [llama.blood (Heman10x-NGU)](https://github.com/Heman10x-NGU/llama.blood) — LLM inference engine written from scratch in Blood 0.0.22 with its own Apple Metal and NVIDIA CUDA kernels: runs Llama 3.2/3.1 and Qwen3 from unmodified GGUF, plus Inkling 2 Mini from raw checkpoints on CUDA, with a no-network CLI and OpenAI/Anthropic API server built for many agents sharing one prompt/KV prefix. *(community · active · MIT · Blood 0.0.22)*
- [llama.blood (Traves-Theberge)](https://github.com/Traves-Theberge/llama.blood) — LLM inference engine written in Blood focused on safe loading of untrusted GGUF model files, claiming 178 model architectures across x86-64 CPUs, NVIDIA GPUs and the browser (Wasm), with CLI, OpenAI-compatible server and Hugging Face conversion tools. *(community · experimental · MIT · Blood 0.0.21)*
- [llm.blood](https://github.com/bruce3401/llm.blood) — Small Llama inference engine in Blood (~1,400 lines) running llama2.c-format models as floats or INT8 across many threads, tested against llama2.c. *(community · experimental · Apache-2.0 · Blood 0.0.23)*
- [marrow (codepawl)](https://github.com/codepawl/marrow) — ML framework in Blood: PyTorch-compatible tensors, autograd, neural-network modules, optimizers, tokenizer and .pt2 runtime, with Metal/CUDA backends and published benchmark receipts. *(community · active · MIT · Blood 0.0.22)*
- [mcp-blood-sdk](https://github.com/reality-tunnel/mcp-blood-sdk) — Model Context Protocol SDK implementing servers and clients over Streamable HTTP and stdio. *(community · experimental · Apache-2.0 · Blood 0.0.25 (main); v0.4.0 release pins 0.0.21)*
- [microGPT-Blood](https://github.com/vixhal-baraiya/microgpt-blood) — Character-level GPT (forward pass, backprop, Adam, sampling) trained and run in one dependency-free Blood file using only std; trains on ~32k names and generates new ones. *(community · experimental · MIT · Blood 0.0.22)*
- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) — Unofficial OpenRouter SDK covering chat, streaming, embeddings, media generation, files, batches and account operations. *(community · experimental · Apache-2.0 · Blood 0.0.20)*
- [phonema](https://github.com/tedin7/phonema) — Pure-Blood Whisper GGML speech-to-text inference engine (99+ languages, language detection, timestamps, translation) plus a mixed-precision sub-4-bit model shrinker; zero FFI, zero unsafe, zero host I/O in the core. *(community · experimental · MIT · Blood 0.0.23)*
- [qwen4-blood-spark](https://github.com/jayleaton/qwen4-blood-spark) — Native Blood + sm_121a CUDA inference engine for Qwen4-35B-A3B EXL3 with DFlash2 speculative decoding, targeting NVIDIA DGX Spark (GB10), with an OpenAI-compatible server. *(community · experimental · Apache-2.0 · Blood 0.0.19)*
- [tinyasr.blood](https://github.com/mahimairaja/tinyasr.blood) — TinyASR speech model ported to Blood with hand-written Metal kernels: offline + live-mic transcription on Apple Silicon with Silero VAD cuts, output matches original within punctuation; author bench 10 min audio in ~3s on M4, macOS-only, not notarized. *(community · active · Apache-2.0 · Blood 0.0.26)*
- [type-o](https://github.com/oorestisime/type-o) — Provider-agnostic AI-model client SDK with one interface over multiple LLM providers. *(community · experimental · MIT · Blood 0.0.22)*

- [bloodflow](https://github.com/wojteksacewicz/bloodflow) — Blood port of gflow-rs, the Rust Google Flow CLI+MCP (itself a Python-to-Rust port): ~8k LOC, 217/217 commands byte-parity claimed; README says use gflow-rs for production or Windows. *(community · experimental · MIT · Blood 0.0.19)*
- [magi-tokenizer](https://github.com/magimetal/magi-tokenizer) — BPE tokenizer with Blood and Rust editions of the author's own Rust tokenizer maintained side by side; author claims 15.34x vs tiktoken-rs across 42/42 comparisons. *(community · experimental · Apache-2.0 · Blood 0.0.23)*
- [bigatoken](https://github.com/bhavnicksm/bigatoken) — Complete Blood rewrite of GigaToken (Rust BPE tokenizer) claiming 100% oracle parity and 2.8-7.9x speedups. *(community · experimental · MIT · Blood 0.0.22)*
- [Blood Embedder](https://github.com/osblood/blood_embedder) - Local text embeddings, reranking, entity extraction, and semantic clustering inference service in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Voice](https://github.com/osblood/blood_voice) - Pure-Blood offline speech-to-text (hvoice, tinyasr + Silero VAD) and offline text-to-speech (htts, Gradium Phonon 31M Q8_0) inference engine on CPU. *(community . active . Apache-2.0 . Blood 0.0.29)*
## Networking & Servers

Official HTTP/gRPC/MCP/QUIC packages, community web frameworks, and network applications. Anything terminating TLS with Blood's own stack inherits the unaudited-crypto warning — Anomaly recommends terminating TLS in front of Blood (Caddy/nginx/HAProxy/Cloudflare) or linking an audited native library. (13 entries)

- [grpc (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/grpc) — gRPC clients and servers in Blood (streaming, metadata, deadlines, cancellation) over pkg/http and pkg/tls, with Protobuf code generation via pkg/proto.gen. *(official · active · MIT)*
- [http (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/http) — HTTP/1.1 and HTTP/2 clients and servers in Blood with routing, forms, cookies, HTML, SSE and WebSockets, plus @derive(http.Api) router/client generation; HTTP/3 available via pkg/http.h3 over QUIC. *(official · active · MIT)*
- [mcp (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/mcp) — Pure-Blood sans-I/O Model Context Protocol server core (pkg/mcp) with a newline-delimited JSON-RPC stdio transport (pkg/mcp/stdio), zero unsafe. *(official · experimental · MIT)*
- [quic (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/quic) — Interoperable QUIC v1 transport for Blood (RFC 9000/9001/9002 and extensions) backed by libngtcp2 and OpenSSL through a narrow C shim, with pure-Blood wire primitives. *(official · experimental · MIT)*
- [Artery](https://github.com/DavideCarvalho/artery) — Batteries-included full-stack framework: controllers, ORM, React/Vue/Svelte pages, jobs, cache, sessions, mail, realtime and i18n. *(community · experimental · MIT · Blood 0.0.22 or 0.0.23)*
- [Bloodfrost](https://github.com/getbloodfrost/bloodfrost) — Single-binary OpenAI-compatible LLM gateway written in Blood 0.0.25: streaming SSE proxying, model-alias rewriting, Argon2id accounts, teams/RBAC, virtual keys, budgets/rate limits and an embedded admin console. *(community · active · Apache-2.0 · Blood 0.0.25)*
- [btorrent](https://github.com/nexxeln/btorrent) — BitTorrent library modeled on libtorrent: TCP/uTP/WebRTC, v1/v2/hybrid torrents, magnet links, DHT, trackers, web seeds and I2P, with C and Python interfaces. *(community · experimental · MIT · Blood 0.0.19 (exactly; newer tried and failing))*
- [bxum](https://github.com/ryuzcorp/bxum) — Axum-style routing, extractors and middleware built only on Blood's standard library, including its HTTP/1.1 server. *(community · experimental · MIT · Blood 0.0.25)*
- [redweft](https://github.com/danjdewhurst/redweft) — Agent-first web framework whose routes can be inspected and exercised offline, then served as HTML/JSON with OpenAPI and MCP surfaces. *(community · experimental · MIT · Blood 0.0.25)*
- [torrential](https://github.com/nexxeln/torrential) — Film/show finder and streaming torrent client rewritten in Blood (0.9.0, replacing libtorrent, on btorrent): watch while downloading on computer/phone/TV, server/Docker modes, TUI + JSON CLI, Prowlarr/Jackett indexers, agent skill; never seeds. *(community · active · MIT · Blood 0.0.26)*
- [Vein](https://github.com/psnwd/vein) — HTTP framework for Blood built on pkg/http: direct routing with typed inputs/binding, validation, middleware, sessions, templates, streaming, SSE, WebSockets, TLS and HTTP/2. *(community · active · MIT · Blood 0.0.25)*

- [robrowser-remoteclient](https://github.com/ubermanu/robrowser-remoteclient) — roBrowser asset server rewritten in Blood from the author's Rust version (merged PR #4): serves Ragnarok Online client assets over HTTP with GRF archive lookup and filename search. *(community · experimental · unknown · Blood 0.0.24)*
- [Bloodana](https://github.com/grotadmorv/bloodana) — Grafana rebuilt in Blood: dashboards (26 panel kinds), PromQL, transformations and alerting in one self-hosted program, Prometheus/Loki/CSV/JSON sources, Grafana import/export; author benchmark claims 11 MB binary and Grafana OOM in ~7s at 500 watchers on 1 GB while Bloodana keeps running — author's measurements, not endorsed. *(community · experimental · MIT · Blood 0.0.26)*
## Systems, OS, Embedded & WebAssembly

The compiler and standard library, an OS experiment, a WASM runtime, embedded tooling, mobile frameworks, language implementations written in Blood, and a container engine. (11 entries)

- [Blood compiler (compiler/)](https://github.com/anomalyco/blood/tree/HEAD/compiler) — Self-hosting Blood compiler source inside the main repository. *(official · active · MIT)*
- [Blood standard library (std/)](https://github.com/anomalyco/blood/tree/HEAD/std) — In-repo standard library: core types, collections, JSON, crypto, compress, tasks/concurrency, sys services, SIMD and more; browsable via blood guide std / blood map. *(official · active · MIT)*
- [Blood Native](https://github.com/erkamyaman/blood-native) — Framework for building iOS and Android apps in Blood with real native views, run through Expo. *(community · active · MIT · Blood 0.0.23)*
- [Blood OS](https://github.com/rezk2ll/blood-os) — Desktop operating system written from scratch in Blood, from boot sector to web browser, with windowed desktop, terminal, editor, Markdown viewer, its own TCP stack and a 3D game; boots in QEMU, parts also run in the browser. *(community · experimental · MIT · Blood 0.0.22)*
- [blood-esp](https://github.com/nskier/blood-esp) — Bare-metal ESP32-C6 (RISC-V RV32IMAC) toolchain for Blood: peripheral register definitions, HAL, pure-Blood TCP/IP stack and an IR retargeter, running firmware without ESP-IDF/FreeRTOS on stock Blood 0.0.25. *(community · experimental · MIT · Blood 0.0.25)*
- [bloodywasm](https://github.com/ilyasakin/bloodywasm) — Pure-Blood WebAssembly 1.0 + WASI Preview 1 runtime (bulk memory, v128 SIMD) with zero unsafe and zero host syscalls, shipped as native CLI, C ABI and a zero-import Wasm-in-Wasm build with browser playground. *(community · active · MIT)*
- [Bone Native](https://github.com/tuancookiez-hub/bone-native) — Framework for iPhone and Android apps in pure Blood with the phones' own native views and no Swift/Java/Kotlin/JavaScript files in app or framework (except a small Swift alarm shim). *(community · experimental · MIT · Blood 0.0.25)*
- [Firefly](https://github.com/OneNoted/blood-firefly) — Headless 16-bit software computer with 4,096 words of RAM that you can step instruction by instruction, with its own assembler, small language, shell OS and pen plotter. *(community · active · unknown)*
- [php-blood](https://github.com/artisan-build/php-blood) — Experiment reproducing PHP 8.5's value model and shared references in Blood's one-owner-per-value world, running a small subset of PHP. *(community · active · MIT · Blood 0.0.19)*
- [Spruce](https://github.com/OneNoted/blood-spruce) — Small scripting language implemented in Blood with a bytecode compiler, stack machine, diagnostics and a time-travel debugger that steps backwards from a crash to its cause. *(community · active · unknown)*
- [Vessel](https://github.com/syedmuzamilm/vessel) — OCI container engine, multi-stage DAG builder, Compose orchestrator, TUI and native desktop app written 100% in Blood (2.2 MiB CLI): builds Dockerfile/Containerfile or its own Vesselfile (zstd, squash, cgroup limits) with no build daemon; author speed claims are FROM-scratch COPY workloads, live VM/docker.sock on roadmap. *(community · experimental · unknown · Blood 0.0.19)*

## Games, Graphics & Media

Official UI/audio/image/shader packages and Bloodshot film studio, plus community game engines, games, and renderers. (25 entries)

- [audio](https://github.com/anomalyco/blood/tree/HEAD/pkg/audio) — Sound synthesis, scores and ready-made effects (with audio.sfx). *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*
- [Bloodshot](https://github.com/anomalyco/bloodshot) — Code-first film studio written in Blood by Anomaly: 3D modeling, path tracing, simulation/FX, 2D motion graphics, compositing, editing and sound mixing in one codebase, each film compiling to a single ~5 MB native binary with deterministic per-frame rendering. *(official · experimental · MIT · Blood 0.0.23)*
- [gpu](https://github.com/anomalyco/blood/tree/HEAD/pkg/gpu) — Building blocks for GPU hosts, with a simulator for tests. *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*
- [image](https://github.com/anomalyco/blood/tree/HEAD/pkg/image) — Decodes, resizes and encodes images, also from C and WebAssembly (image.cabi). *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*
- [shader](https://github.com/anomalyco/blood/tree/HEAD/pkg/shader) — WGSL fragment shaders that also run on the CPU. *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*
- [b2d](https://github.com/bjarneo/b2d) — Fast 2D/3D game engine for Linux and Android in Blood with a callback-free loop API and ten single-file example games whose art and sound are generated in code. *(community · active · MIT · Blood 0.0.22)*
- [blooddoom](https://github.com/ilyasakin/blooddoom) — DOOM engine written from scratch in Blood that plays .wad files in the terminal or the browser. *(community · active · MIT)*
- [blood-media](https://github.com/mweinbach/blood-media) — Pure-Blood clean-room media toolkit aiming at FFmpeg's container/codec/HDR/spatial-audio stack as a CLI, library, C ABI and WebAssembly module, with an agent JSON job interface; early workspace scaffold (0.1.0-dev) with planned-vs-implemented format counts reported by its summary command. *(community · experimental · unknown · Blood 0.0.23)*
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) — HTML-to-video engine written in Blood: renders HTML/CSS/SVG/canvas/WebGL/GSAP animations to MP4/WebM/MOV/GIF from the CLI with no Chrome, Puppeteer or GPU. *(community · active · Apache-2.0)*
- [Bloodopolis](https://github.com/SuarezPM/bloodopolis) — Port of the Micropolis city simulation to Blood that runs 1,000 cities at once in a browser tab. *(community · active · GPL-3.0 · Blood 0.0.23)*
- [Fletch](https://github.com/jonathanperis/fletch) — Native 2D/3D game and graphics engine in Blood: pure-core rendering, physics, animation, terrain, text and streaming audio across 7 backends (headless software, Metal, Vulkan, D3D11, Wasm WebGPU/WebGL2). *(community · experimental · MIT OR Apache-2.0 · Blood 0.0.22)*
- [mandelblood](https://github.com/fbehrens/mandelblood) — Deep-zoom Mandelbrot explorer with arbitrary-precision maths written in Blood, compiled to a 19 KB WebAssembly module. *(community · experimental · unknown)*
- [Marrow](https://github.com/MarrowMC/marrow) — Standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft (no Forge/Fabric) and runs sandboxed Blood mods from compact .clot modpacks with deny-by-default permissions. *(community · active · MIT · Blood 0.0.25)*
- [Pulse](https://github.com/michidk/pulse) — Cross-platform 3D game engine in Blood designed for coding agents: Vulkan rendering, Rapier physics, WebGPU build and a CLI to run, drive and test games headlessly. *(community · experimental · MIT · Blood 0.0.23)*
- [Retina](https://github.com/BenGFly/retina) — GPU path tracer for animated films written in Blood, talking to Vulkan directly with hardware ray tracing; engine, scenes and animation are Blood code with no imported models or texture files in the showcase film. *(community · active · MIT)*
- [smear](https://github.com/alecharmon/smear) — FFmpeg-compatible audio/video CLI in Blood for Linux and macOS: native stream-copy trims, audio extraction and thumbnails, transparent fallback to an installed FFmpeg for the rest, ffprobe-compatible probe and a bundled agent skill; v0.1.0 release smoke-tested 2026-12-30. *(community · active · MIT · Blood 0.0.25)*
- [Systole (game engine)](https://github.com/gensprite-org/systole) — Small 2D/3D game engine in Blood built for coding agents: JSON scenes, ordinary Blood game code, and command-driven run/check workflows; explicitly experimental and pinned to an exact Blood version. *(community · active · MIT · Blood 0.0.23)*

- [BeichenMC](https://github.com/beichenmc/beichenmc) — Minecraft Java server rewritten in Blood from the author's Rust v0.5.x (archived rust-v0.5 branch): 78 packages, 27 plugins, Linux-only alpha; Rust still wins some of the author's own benchmarks. *(community · experimental · MIT · Blood 0.0.23)*
- [zelda-blood-recomp](https://github.com/IgorWarzocha/zelda-blood-recomp) — Ocarina of Time recompilation runtime rewritten in Blood from the author's ~200k-line Rust version (19 crates, rust branch): host, Vulkan, shader compiler and lifter ported, default branch is Blood with zero Rust. *(community · experimental · GPL-3.0 · Blood 0.0.23)*
- [Blood CAD](https://github.com/osblood/blood_cad) - Parametric 2D sketching and 3D solid modeling CAD studio written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Film](https://github.com/osblood/blood_film) - Non-linear video editor in Blood with timeline, color grading, and audio mixing. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Music](https://github.com/osblood/blood_music) - Local-first music creation studio, ABC score editor, and multi-stem mixer written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Photo](https://github.com/osblood/blood_photo) - Native non-destructive raster photo editor and imaging service written in Blood with GPU preview rendering. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Vector](https://github.com/osblood/blood_vector) - Native vector graphics editor, bezier path designer, and SVG studio written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Video Director](https://github.com/osblood/blood_video_director) - Multi-track video director with transcript-driven editing, captions, and visual effects in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
## Desktop, Office & Productivity

The thinnest flagship domain at verification time: the official `ui` package and a handful of community desktop apps. No credible office/productivity suite written in Blood was found. (19 entries)

- [pdf](https://github.com/anomalyco/blood/tree/HEAD/pkg/pdf) — Reads, splits and merges PDFs, and extracts raw text. *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*
- [ui (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) — Native GPU-drawn desktop UI library in Blood: layout, text, controls, keyboard/screen-reader support and animation, with hosts for macOS/Linux/Windows plus iOS, Android and web (ui.app/ui.desktop/ui.android/ui.web). *(official · active · MIT)*
- [Bloodstream](https://github.com/erik-kroon/bloodstream) — Native Mac streaming app written in Blood (find a film/show, press Play, watch while it downloads) in a 4.8 MB download with no browser inside and no account; Linux version in early form. *(community · active · MIT · Blood 0.0.25)*
- [DiskPulse](https://github.com/ngutman/diskpulse) — macOS disk-usage analyzer whose core engine is Blood compiled to a native static library behind a SwiftUI/AppKit interface over Blood's C ABI; read-only by default and fully local. *(community · experimental · MIT · Blood 0.0.19)*
- [Napkin Canvas](https://github.com/rassul-red/napkin-canvas) — Mac/Linux desktop app written in Blood that lays out an agent's HTML design files (slides, pages, app screens) on one live board and redraws them on save, rendering without a browser inside. *(community · active · MIT)*
- [pdfblood](https://github.com/ohernandezdev/pdfblood) — Read, edit and make PDFs from one small Blood binary: exact tables/clean Markdown extraction, HTML-to-PDF without a browser, merge/split/forms/compress/AES-256/PII redaction, pip/npm/Homebrew installs and a bundled agent skill; author benchmarks vs Python/Java/Chromium baselines. *(community · active · MIT)*
- [rook](https://github.com/raythurman2386/rook) — Starship-compatible cross-shell prompt written from scratch in pure Blood, with 112 modules, TOML config, presets and shell hooks. *(community · active · MIT · Blood 0.0.22)*

- [Blooder](https://github.com/lucasmarujo/blooder) — Light native Docker desktop app for Windows and Linux written in Blood (no Electron/webview): containers/Compose/images/volumes, import from Docker Desktop, Podman support; containers run on Moby/containerd/runc. **Proprietary freeware, not open source** (free to use, no copy/modify/sell). *(community · experimental · proprietary)*
- [Blood Launcher](https://github.com/davidpdrsn/blood-launcher) — macOS keyboard launcher rewritten in Blood from the author's Rust+Rune version; shipped app with emoji and clipboard features. *(community · experimental · unknown · Blood 0.0.19)*
- [sanguina](https://github.com/ismaelosuna7824/sanguina) — Live-wallpaper app rewritten in Blood from frame-rust; author benchmarks claim 2.0x less memory/CPU and 4.7x smaller binary vs frame-rust 3.2.0. *(community · experimental · GPL-3.0)*
- [Bloodmail](https://github.com/DeepanshuMishraa/bloodmail) — Local-first native desktop mail and calendar client in Blood for Gmail, Outlook/Microsoft 365, Fastmail and custom IMAP/SMTP/DAV: bring-your-own OAuth, encrypted local indexes, opt-in AI/MCP agents, native AppKit/Win32/X11 hosts (bloodmail.dipxsy.app). No LICENSE file despite open-source launch claim. *(community · active · unknown)*
- [Patch](https://github.com/smrdotgg/patch) — Fully native desktop GitHub client in Blood using only its own packages: code, issues, pull requests with diffs and Actions runs, signing in through the installed GitHub CLI (`gh auth login`), installers at patch.smr.gg. No LICENSE file. *(community · active · unknown · Blood 0.0.26)*
- [Blood Business](https://github.com/osblood/blood_business) - CRM, deals, contracts, books, people, and invoices service and native desktop studio written in Blood over binary RPC. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Communicator](https://github.com/osblood/blood_communicator) - Local-first messaging service and native desktop chat, mail, calendar, and contacts clients written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Navigator](https://github.com/osblood/blood_navigator) - Native GPU desktop shell and app launcher in Blood using BloodHeroUI (PoraUI), featuring file management, native pure-Blood Books reader, Marketplace installer, browser tabs, and OpenRouter/local AI assistant. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Office](https://github.com/osblood/blood_office) - Native word processor, spreadsheet, and presentation suite written in Blood with DOCX/XLSX/PPTX/PDF support and directory-based export/import. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Planner](https://github.com/osblood/blood_planner) - Projects, Kanban boards, milestones, SWOT analysis, and time tracking service and desktop app written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Blood Whiteboard](https://github.com/osblood/blood_whiteboard) - Collaborative infinite-canvas whiteboard, shapes, diagrams, and presentation studio written in Blood. *(community . active . Apache-2.0 . Blood 0.0.29)*
- [Hero Blood OS (blood_release)](https://github.com/osblood/blood_release) - Self-contained local desktop workspace distribution written in Blood 0.0.29 for Linux x86_64 and macOS Apple Silicon arm64, bundling Navigator, Office, Business, Planner, Foundry, Communicator, Lab, Proc, offline Voice, and native offline manuals. *(community . active . Apache-2.0 . Blood 0.0.29)*
## Security & Cryptography

⚠️ **Unaudited.** Anomaly's own warning covers `std.crypto`, BLAKE3 in `std.hash`, and `pkg/bls|jwt|kzg|merkle|secp256k1|tls` (plus anything built on them): "early pre-alpha, and nobody independent has audited them… Do not use them in production." Community auth/scanner/firmware entries carry the same caveat; several authors say "not for real users" themselves. (9 entries)

- [crypto](https://github.com/anomalyco/blood/tree/HEAD/pkg/crypto) — Swappable Crypto service (early); unaudited, do not use in production. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [jwt](https://github.com/anomalyco/blood/tree/HEAD/pkg/jwt) — Signs and verifies JSON Web Tokens (early); built on unaudited crypto, do not use in production. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [secp256k1](https://github.com/anomalyco/blood/tree/HEAD/pkg/secp256k1) — ECDSA verification and key recovery, through `libsecp256k1`. *(official · experimental · MIT · Blood tracks compiler release tag (blood pkg add))*
- [tls (official package)](https://github.com/anomalyco/blood/tree/HEAD/pkg/tls) — Sans-I/O TLS 1.3 and X.509 path validation implemented in Blood (pkg/tls core, pkg/tls/io socket layer), used by http/pg/redis and other first-party packages. *(official · experimental · MIT)*
- [Blood Oath (baronunread)](https://github.com/baronunread/blood-oath) — Accounts and sign-in library for Blood apps in the spirit of Better Auth: passwords, email confirmation/reset, GitHub sign-in, passkeys and TOTP two-factor, backed by SQLite or PostgreSQL. *(community · experimental · MIT · Blood 0.0.25)*
- [Blood Transfusion](https://github.com/robzilla1738/blood-transfusion) — End-to-end encrypted file transfer between two computers with a short code and no accounts; transfer, encryption and CLI written in Blood, with a small Rust desktop window. *(community · active · MIT · Blood 0.0.19)*
- [blood-tls](https://github.com/0xMassi/blood-tls) — From-scratch experimental TLS 1.2/1.3 and HTTP/2 client, benchmarked against rustls, Go, OpenSSL and BoringSSL. *(community · experimental · MIT · Blood 0.0.22)*
- [bloodkey-rp2350](https://github.com/UnderLotus/bloodkey-rp2350) — Experimental FIDO2/CTAP2 USB security-key firmware for RP2350 (RISC-V): Blood 0.0.24 owns the CTAP2 state machine/CBOR/passkeys while C/mbedTLS provides P-256 crypto, tested on physical Waveshare boards. *(community · experimental · MIT · Blood 0.0.24)*
- [HOL Blood Scanner](https://github.com/hashgraph-online/blood-scanner) — Security scanner and linter for Blood projects: static checks for committed secrets, unpinned dependencies, native code and unsafe workflows, producing a trust score and SARIF report as CLI and GitHub Action. *(community · active · Apache-2.0 · Blood 0.0.25)*

## First-Party Packages (General)

Anomaly's in-repo `pkg/` index (91 packages at verification time, fetched at the compiler's release tag — there is no central third-party registry) and general-purpose first-party packages not placed in a domain section above. Domain packages (bsqlite, gguf, http, tls, ui, …) appear in their flagship sections. (4 entries)

- [Blood first-party packages index (pkg/)](https://github.com/anomalyco/blood/tree/HEAD/pkg) — Index of Blood's own packages, fetched at the compiler's release tag via blood pkg add <name>; no central registry for third parties. *(official · active · MIT)*
- [regex](https://github.com/anomalyco/blood/tree/HEAD/pkg/regex) — Regular expressions. *(official · active · MIT · Blood tracks compiler release tag (blood pkg add))*

- [bgrep](https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep) — Official Blood replacement for ripgrep (Rust): drop-in rg flags and output including --json, gitignore-aware walking, installable via Homebrew/Arch/releases. *(official · active · MIT · Blood tracks compiler release)*
- [bfd](https://github.com/anomalyco/blood/tree/HEAD/apps/bfd) — Official Blood replacement for fd (Rust): fd-compatible file finder with a conformance suite and documented differences from upstream. *(official · active · MIT · Blood tracks compiler release)*
## Community Libraries (General)

General-purpose community libraries and collections not placed in a domain section above. Domain libraries (web frameworks, DB clients, AI SDKs, …) appear in their flagship sections. The long tail is hundreds of tiny packages (`topic:blood-lang` passed 1,100 repos within five days of launch); this is a curated head, not a census. (8 entries)

- [batatui](https://github.com/orhun/batatui) — Terminal UI library porting Ratatui's widget/layout model to Blood. *(community · experimental · MIT · Blood 0.0.19)*
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) — Unofficial AWS SDK with a generated client per AWS service from Smithy models, layered on the AWS Common Runtime. *(community · experimental · Apache-2.0 · Blood 0.0.25)*
- [blood-libs](https://github.com/msalexms/blood-libs) — Catalog/monorepo of standalone MIT libraries extracted from a terminal project, spanning networking/SSH, MCP, OS/security, desktop/UI, text, media and TUI. *(community · experimental · MIT · Blood 0.0.23 and 0.0.19 releases)*
- [blood-ports](https://github.com/Kyza/blood-ports) — Ports of pure-logic Rust crates (hashers, text, Unicode, codecs, formats, math) grouped into dependency-free Blood libraries. *(community · experimental · MIT OR Apache-2.0 · Blood 0.0.25)*
- [discord.blood](https://github.com/infinitytmbots/discord.blood) — Discord bot library where commands are structs, so option mistakes are caught at compile time. *(community · experimental · MIT · Blood 0.0.25)*
- [graphql.blood](https://github.com/cjanietz/graphql.blood) — Dependency-free GraphQL parser/validator for executable documents and SDL, with schema building from introspection JSON. *(community · experimental · MIT · Blood 0.0.25)*

- [blood_libs (mizchi)](https://github.com/mizchi/blood_libs/pull/4) — Ports of 156 top crates.io crates to Blood (itertools, encoding_rs, html5ever, selectors, bincode, rustc-demangle, crypto, formats, math) with 1,375,340 differential test cases and zero mismatches claimed. *(community · experimental · per-crate (see licenses/crates.md) · Blood 0.0.22)*
- [oxc-resolver-blood](https://github.com/JonathanSchndr/oxc-resolver-blood) — Blood port of the Rust oxc_resolver crate (11.25.1) module-resolution algorithm with a 1:1 parity suite; published run has Rust slightly ahead warm, Blood binary under one-third the size. *(community · experimental · unknown · Blood 0.0.20)*
## Rust to Blood Ports and Replacements

The launch-week genre: existing Rust apps, crates and codebases ported or rewritten in Blood, mostly shared on X. Every row names its provenance; rows found via GitHub/blogs instead of X say so. **All size/speed numbers are author claims, attributed, not endorsed** — and the honest pattern in several reports is that Rust build flags (`opt-level="z"`, fat LTO, `incremental=true`) discovered during the port captured most of the win, which the port-and-back case studies state themselves. Full detail, exclusions and coverage limits: [docs/rust-to-blood.md](docs/rust-to-blood.md).

| Blood artifact | Rust original | Shared via | Notes |
| --- | --- | --- | --- |
| [Blood compiler](https://github.com/anomalyco/blood/tree/HEAD/compiler) | Blood's own initial Rust compiler | [X @kitlangton 2026-12-22](https://x.com/kitlangton/status/2135472602982600947) | "the initial rust version of the compiler ground to a halt… the best way to prove blood out was to self-host" |
| [bgrep](https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep) | ripgrep | Blood launch coverage | Official drop-in `rg` replacement; some flags unimplemented |
| [bfd](https://github.com/anomalyco/blood/tree/HEAD/apps/bfd) | fd | Blood launch coverage | Official `fd`-compatible finder with conformance suite |
| [bloodflow](https://github.com/wojteksacewicz/bloodflow) | gflow-rs (Google Flow CLI) | [X @wojteksacewicz 2026-12-23](https://x.com/wojteksacewicz/status/2135666557724618997) | 217/217 commands byte-parity claimed; use Rust original for production/Windows |
| [Blood Launcher](https://github.com/davidpdrsn/blood-launcher) | Author's Rust+Rune launcher | [X @DavidPdrsn 2026-12-23](https://x.com/DavidPdrsn/status/2135537059058401684) | Shipped macOS app |
| [sanguina](https://github.com/ismaelosuna7824/sanguina) | frame-rust wallpaper app | X via buildwithblood | 2.0× less mem/CPU, 4.7× smaller claimed |
| [magi-tokenizer](https://github.com/magimetal/magi-tokenizer) | Author's Rust BPE tokenizer | X via buildwithblood | Both editions maintained; 15.34× vs tiktoken-rs claimed |
| [Thirtyfour for Blood](https://github.com/stevepryde/thirtyfour-blood) | thirtyfour crate | GitHub | Same-author port, 100% pure Blood claimed |
| [batatui](https://github.com/orhun/batatui) | Ratatui | [X @orhundev 2026-12-23](https://x.com/orhundev/status/2135745298819383689) | Port by Ratatui's maintainer |
| [blood-ports](https://github.com/Kyza/blood-ports) | 46 pure-logic crates | GitHub | Hashers, text, unicode, codecs, formats, math |
| [blood_libs (mizchi)](https://github.com/mizchi/blood_libs/pull/4) | 156 crates.io crates | GitHub PR | 1,375,340 differential cases, 0 mismatches claimed; merge state unconfirmed |
| [oxc-resolver-blood](https://github.com/JonathanSchndr/oxc-resolver-blood) | oxc_resolver crate | Bluesky | Parity suite; Rust slightly ahead warm in published run |
| [pgood (Aorta)](https://github.com/eeeebbbbrrrr/pgood) | pgrx (Postgres extensions) | [X @zombodb 2026-12-23](https://x.com/zombodb/status/2135530547174924355) | Blood's pgrx equivalent, early/experimental |
| [kron](https://github.com/samuellawrentz/kron) | Author's Rust cron tool | Blog 2026-12-28 | Rust files removed; old Rust tests pass claimed |
| [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) | uv (Astral) | Blog 2026-12-23 | 37,839 LOC rewrite; upstream still far faster on lock/install |
| [bigatoken](https://github.com/bhavnicksm/bigatoken) | GigaToken | GitHub | 100% oracle parity claimed |
| [firecrawl-blood (fcb)](https://github.com/kllymx/firecrawl-blood) | Firecrawl Local CLI | GitHub | Partial: no JS rendering/PDF/search |
| [BeichenMC](https://github.com/beichenmc/beichenmc) | Author's Rust Minecraft server | GitHub | Linux-only alpha; Rust wins some own benchmarks |
| [zelda-blood-recomp](https://github.com/IgorWarzocha/zelda-blood-recomp) | ~200k-line Rust OoT recomp | Blog/GitHub | Biggest codebase port found; zero Rust on default branch |
| [robrowser-remoteclient](https://github.com/ubermanu/robrowser-remoteclient) | Author's Rust asset server | GitHub | Merged port PR; filename parity claimed |
| [blood-anything](https://github.com/vincentkoc/blood-anything) | — migration tool (incl. Rust) | [X @vincent_koc 2026-12-23](https://x.com/vincent_koc/status/2135678873220375004) | Ports functions/small CLIs, diffs behavior before switching |
| [paint2blood](https://github.com/haalp/paint2blood) | — porting tool (incl. Rust) | X via buildwithblood | 3,451/4,077 Rust functions auto-ported claimed |

Port-and-back and post-only case studies (no public Blood code; claims attributed, baselines often unoptimized Rust):

| Case | Shared via | Claim |
| --- | --- | --- |
| land (Ataraxy Labs CI, ~67,000 LOC Rust) | [X @rs545837 2026-12-23](https://x.com/rs545837/status/2135626832636743782) | Ported, raced on same Mac, **went back to Rust**; two config lines did most of it; Blood slower on DB calls/queue throughput |
| mu (LLM CLI) | [X @MameliFilippo 2026-12-22](https://x.com/MameliFilippo/status/2135517000004784316), [back to Rust 2026-12-26](https://x.com/MameliFilippo/status/2136782384594882737) | Ported in ~10 min, binary −32%; optimizations brought back to Rust, not switching; `opt-level="z"`+fat LTO alone matched the size |
| Stillroom backend | [X roundup @prasad_pilla 2026-12-23](https://x.com/prasad_pilla/status/2135804702155759880) | 11× smaller binary, 3.5× lower startup memory claimed; Rust original public, no Blood repo found, original post not captured |
| Internal DB client | [X @juanzuluaga 2026-12-23](https://x.com/juanzuluaga/status/2135749176822542598) | 78MB→8MB, ~25% faster, 5min→11s builds claimed; unnamed/internal, author questioned own setup |
| Game engine (partial) | [X @julionavrr 2026-12-23](https://x.com/julionavrr/status/2135532094147432832) | Couple of systems moved, 1.4× faster, ~40% less RAM claimed; in-progress, post-only |

## Benchmarks & Performance Audits

Official benchmark suites plus independent audits. **Every number is attributed, none is endorsed here.** Anomaly's headline claims (bgrep 2.37× ripgrep, bjq 15× jq, Wasm 25–27% smaller than Rust) rest on pre-launch v0.0.17 receipts its own repo tags exploratory/not bare-metal (shared VM, 564/887 rows noisy, 1/6 suites qualified); it also publishes losses. Independent testers found redesign, not language, drove most B-tree gains in one porting study. (6 entries)

- [Blood WebAssembly benchmarks (bench/wasm)](https://github.com/anomalyco/blood/tree/HEAD/bench/wasm) — In-repo WebAssembly benchmark module and size comparison against a Rust version. *(official · active · MIT)*
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) — Reproducible benchmark suite comparing Blood against Rust, C, C++, Go, Zig and Rattle, with methodology, receipts and honest losses/noise disclosures. *(official · active · MIT · Blood compiler pin 0.0.19; displayed receipts v0.0.17 (exploratory, shared VM))*
- [Blood Against Goose and Rattle: a Rust-Speed Port with Runtime Contracts and No Proofs](https://dev.to/alexmikhalev/blood-against-goose-and-rattle-a-rust-speed-port-with-runtime-contracts-and-no-proofs-1g13) — Independent substrate benchmark (Aho-Corasick, hashing, ordered map) ported to pure Blood and timed against Rust and Goose on a pinned core, with bit-exact sink checks. *(third-party · active · unknown · Blood 0.0.20)*
- [BLOOD Benchmarks: What They Measure and What Is Missing](https://nexuain.com/blog/blood-comparativas-rendimiento) — Methodology audit attributing each circulating Blood figure to its publisher, machine and version, and listing what still needs rerunning or independent reproduction. *(third-party · active · unknown · Blood 0.0.5-0.0.19 (surveyed))*
- [Blood Programming Language Tested: 13x Faster, or a Tie?](https://www.youtube.com/watch?v=cGYjkdwOkx4) — Video test running Blood's search/JSON tools against ripgrep and jq on a MacBook Pro M4 Pro, with stated inputs/outputs and untested claims named. *(third-party · active · unknown · Blood 0.0.19)*
- [Blood, a New Programming Language, Leads With Big Speed Wins. Its Front Page Leaves Off the Test Conditions](https://hum.vibes.dev/s/blood-language-front-page-speed-figures-leave-off-test-conditions/) — Close reading comparing blood-lang.org headline speed claims with the project's own v0.0.17 records, including single-thread/shared-machine conditions and noisy rows. *(third-party · active · unknown · Blood 0.0.17 (records examined))*

## Articles, Videos & Coverage

Substantive launch-week coverage and hands-on reports. Thin SEO rewrites were excluded. Version pins matter: most pieces tested 0.0.19–0.0.22. (5 entries)

- [BLOOD (Kit Langton launch video)](https://x.com/kitlangton/status/2135472602982600947) — Official launch post/video by Blood creator Kit Langton announcing the public release, presenting speed claims and demos. *(official · active · unknown · Blood 0.0.19)*
- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) — Technical deep dive on memory safety without lifetimes, typed effects, built-in verification, WebAssembly size and pre-alpha limits. *(third-party · active · unknown)*
- [Blood programming language: a first hands-on look](https://www.bitdoze.com/blood-programming-language/) — First hands-on look installing Blood, writing/testing programs, running native UI apps and building for the browser, with measured timings separated from others' claims. *(third-party · active · unknown · Blood 0.0.22)*
- [Blood: The New Programming Language Built for Speed and Safety](https://jamesm.blog/news/blood-programming-language/) — Explainer and timeline of Blood's announcement/release, how ownership/effects/testing work with run examples, attributed speed table, early projects and Kit Langton interviews. *(third-party · active · unknown · Blood 0.0.22)*
- [Why AI Makes New Programming Languages Possible Again](https://www.youtube.com/watch?v=QOGvNOcbE5U) — 47-minute interview with Kit Langton on building Blood's first compiler with agents in about twelve hours, Unison-style hashed definitions, and effects built into the language. *(third-party · active · unknown)*

## Community

Genuinely thin at verification time: the official Discord, GitHub issues (outside PRs are not taken), the Hacker News launch thread, and the X account. No Wikipedia page, Rosetta Code category, Exercism track, dedicated subreddit, newsletter, or forum was found. (4 entries)

- [@blood_lang on X](https://x.com/blood_lang) — Blood's X account, mentioned by early adopters and used to ask what people are building in Blood. *(official · active · unknown · ⚠ unverified)*
- [Blood Discord](https://discord.gg/blood-lang) — Official Discord community invite linked from blood-lang.org homepage and changelog. *(official · active · unknown)*
- [Blood GitHub issues](https://github.com/anomalyco/blood/issues) — Bug reports and ideas; README says outside pull requests are not being taken. *(official · active · MIT)*
- [The Blood programming language (Hacker News launch thread)](https://news.ycombinator.com/item?id=51013015) — Launch discussion thread for anomalyco/blood with extensive debate on agent-written languages, safety, provenance and benchmark conditions. *(community · active · unknown · Blood 0.0.19)*

## Prior-Art Awesome Lists

At least ten `awesome-blood` lists appeared within two weeks of launch. These are listed as prior art only — **nothing was copied from them**; every entry in this repo was verified against its primary repo/site. Scales differ wildly by method (curated lists claim ~167–397 entries; auto-collected indexes claim 2,463–3,682 — their own claims). Two disclose sponsors/paid featured spots. (8 entries)

- [Awesome Blood (ExtraBinoss)](https://github.com/ExtraBinoss/awesome-blood) — Prior-art large index of apps built with Blood plus libraries, developer tools and learning resources, with an interactive website. *(community · active · CC0-1.0)*
- [Awesome Blood (hashgraph-online / HOL)](https://github.com/hashgraph-online/awesome-blood) — Prior-art curated list backed by the HOL Blood Scanner/Registry, with nightly scans, claim-your-listing flow and sponsor sections. *(community · active · Apache-2.0)*
- [Awesome Blood (ibraschwan)](https://github.com/ibraschwan/awesome-blood) — Prior-art curated list of Blood projects/resources with learning, videos, directories/trackers and editor sections, plus a companion website. *(community · active · CC0-1.0)*
- [Awesome Blood (monikalnbo)](https://github.com/monikalnbo/awesome-blood) — Prior-art whole-web index of the Blood ecosystem with machine-readable YAML, query script and twice-daily automated sync from registries/topics/other lists. *(community · active · unknown · Blood 0.0.24 (at writing))*
- [Awesome Blood (neiii)](https://github.com/neiii/awesome-blood) — Prior-art curated list of Blood apps, libraries, tooling, articles and resources with featured projects and generated badges. *(community · active · CC0-1.0)*
- [Awesome Blood (rbobillot)](https://github.com/rbobillot/awesome-blood) — Prior-art collaborative list with official links, editor support, libraries, learning resources and community projects whose build/test status is checked in CI. *(community · active · CC0-1.0)*
- [Awesome Blood (Ucok23)](https://github.com/Ucok23/awesome-blood) — Prior-art curated list covering official resources, guides, first-party tools/packages, community libraries/apps, games and stories. *(community · active · unknown)*
- [Awesome Blood (usamaejaz)](https://github.com/usamaejaz/awesome-blood) — Prior-art curated list of Blood projects, rewrites, tools, benchmarks and discussions, crediting benchmark claims to their makers. *(community · active · CC0-1.0)*

## Notable exclusions

Candidates researched and deliberately left out:

| Excluded | Reason |
| --- | --- |
| jkindrix/blood | Unrelated same-name research language; see disambiguation above. Excluded from every section. |
| Mass-generated port series (e.g. `*-blood` / `*stride` / coreutils clones) | Real code in places, but duplicate padding; a curated head beats a census. |
| Auto-collected indexes claiming thousands of entries | Listed under prior art with their own claims; not used as a source. |
| Thin/SEO launch rewrites | No first-hand testing or added analysis; only substantive coverage kept. |
| blood-lang.org/docs and /guide | 404 at verification time — docs are in-repo / `blood guide`, no hosted docs site. |
| Homebrew `blood` formula as an install recommendation | Still pinned at 0.0.19 while latest was v0.0.25; listed as tooling with the lag flagged. |
| "clot" ORM lead | Could not be located as a Blood ORM repo; excluded rather than guessed. |
| Heman10x-NGU/blood.cpp | Earlier/duplicate home of the same llama.blood project; canonical repo listed instead. |
| 0–2-star forks/clones of flagship projects | Not credible enough next to the verified originals; three distinct llama.blood engines kept, clones dropped. |
| Wikipedia / Rosetta Code / Exercism / subreddit | None exists for Anomaly's Blood at verification time — absence recorded, not filled. |

## Related

More curated lists by the same author:

- [Awesome-rust](https://github.com/dakotac1994/Awesome-rust) — the Rust language ecosystem.
- [Awesome-python](https://github.com/dakotac1994/Awesome-python) — the general Python ecosystem.
- [Awesome-db](https://github.com/dakotac1994/Awesome-db) — database engines by data model.
- [awesome-cli](https://github.com/dakotac1994/awesome-cli) — the broad CLI/TUI tools list.
- [Awesome-terminal](https://github.com/dakotac1994/Awesome-terminal) — terminal emulators and the terminal stack.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome — every entry must be verified against its primary repo/site, with license, status, and Blood-version evidence recorded in `data/blood-lang.json`.

## License

This list is MIT licensed — see [LICENSE](LICENSE). Listed projects keep their own licenses, recorded per entry.
