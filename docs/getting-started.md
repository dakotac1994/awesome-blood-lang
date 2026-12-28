# Getting started with Blood

Blood is Anomaly's pre-alpha systems language ([anomalyco/blood](https://github.com/anomalyco/blood), [blood-lang.org](https://blood-lang.org)). Latest release at this list's verification date (2026-12-27): **v0.0.25**. First public release was v0.0.19 on 2026-12-22 — expect near-daily 0.0.x releases and breaking changes; see [versioning-and-compatibility.md](versioning-and-compatibility.md) and the production-risk guidance in [evaluating-blood.md](evaluating-blood.md) before building anything you depend on.

## Install

Official installer (macOS/Linux):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood new hello && cd hello
blood test
blood run
```

Platforms per the official README:

- **macOS 15+ Apple Silicon** (Xcode Command Line Tools)
- **Linux x86-64** (glibc 2.27+, Clang 16+, Haswell/Zen or newer; `BLOOD_CPU=generic` for older CPUs)
- **Linux arm64** (glibc 2.27+, Clang 16+, Graviton2/Pi 5 or newer)
- **Windows 10/11 x86-64 — experimental throughout 0.x** (see the official Windows guide in the README's Learning section)
- WebAssembly builds need `wasm-ld`

Updates: `blood update` on macOS/Linux (Windows: rerun the installer). Pinned project compiler versions are downloaded on demand. Per Anomaly, "Blood sends no usage data and never checks for updates by itself."

Alternatives: GitHub Releases archives (macOS arm64, Linux x86_64/arm64, Windows x86_64, with `SHA256SUMS.txt`), Nix packagings, and the Anomaly Homebrew tap — note the Homebrew `blood` formula lagged at 0.0.19 when latest was v0.0.25, so check its version before relying on it. No official Docker image/devcontainer existed at verification time.

## Learn the language

There is no hosted docs site (`blood-lang.org/docs` and `/guide` 404). Documentation ships in the repo (`docs/guide/*.md`) and offline via `blood guide`. Start with the official guides listed in the README — language, ownership, effects, packages, upgrading — then community material (two books, two distinct "bloodlings" exercise courses, Blood by Example), minding each resource's pinned Blood version.

Core ideas, from the primary docs only:

- **Ownership without lifetimes/GC** — compile-time ownership checking; "one writer or many readers, with no lifetime syntax"; params are read borrows unless `mut`/`move`; `linear` types are consumed exactly once. ⚠️ The checker has known gaps and "still accepts some unsafe programs."
- **Typed effects/services** — `fn f(x: T) -> U needs { S } fails { E }`; `provide { Layer }` wires implementations at roots so tests can substitute in-memory services. This is a service/capability system, not resumable algebraic-effect handlers (that's the unrelated `jkindrix/blood`).
- **Syntax** — dot paths, never `::`; no imports; `namespace a.b`; exhaustive `match`; generics/traits with `@derive`; runtime-checked `requires`/`ensures` contracts (not proofs).
- **Testing** — inline `test` blocks, property-based testing with shrinking, model checking via `pkg/verify`; incremental `blood check`/`blood test`.

## Editor setup

- Official: `blood lsp` (errors/hover/definition/symbols/folding; **no completion, rename, or find-references yet**), tree-sitter grammar mirror, TextMate/VS Code, Zed, and Neovim support under `anomalyco`. Note: the official VS Code/Zed extensions did not start the LSP at verification time.
- Community: alternative VS Code extensions, Emacs modes, an IntelliJ plugin, a formatter (`bloodier` — there is no official `blood fmt` yet), and playgrounds (all unofficial and version-pinned).
- GitHub Linguist does not detect `.blood` yet (draft PR linguist#8427), so GitHub language stats for Blood repos are unreliable.

## Packages

- Manifest: `package.blood` (a literal `Package { name, version, caps, deps, toolchain }`), plus `workspace.blood`. Capability grants in `caps` must be pasted by consumers.
- First-party packages (91 under `pkg/` at verification time) are fetched at the compiler's release tag: `blood pkg add <name>`.
- **No central third-party registry** in the toolchain: third parties publish by git + tag, added as `github:owner/repo@vX.Y.Z`, with `package.lock`. Third-party registries (e.g. blood.supply, operator unidentified at verification time) are filling the gap — treat them as unofficial.
- Thorn is Anomaly's general CLI-tool package manager written in Blood; it is **not** Blood's library registry.

## Where to ask

Official Discord (`discord.gg/blood-lang`) and GitHub Issues. Outside pull requests are not taken ("Bug reports and ideas are welcome in issues. We're not taking outside pull requests."). No official blog, forum, RFC process, or Discussions existed at verification time.
