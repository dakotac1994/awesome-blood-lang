# Rust to Blood: ports, replacements and case studies

Checked 2026-12-28. This page backs the README's [Rust to Blood Ports and Replacements](../README.md#rust-to-blood-ports-and-replacements) index with provenance, exclusions and coverage limits.

## How this was gathered

Aaron asked for Rust-replacement-by-Blood apps shared on X. Discovery used X search (Google-indexed, incomplete coverage, rate-limited partway), the replies to @blood_lang's "What are you [re]writing in blood?" post (only 33 of 225 replies seen — more ports almost certainly hide there), buildwithblood.com listings tied to X posts, and GitHub/blog searches. Every listed artifact was checked against its primary repo. Rows whose provenance is GitHub/blog/Bluesky rather than X are labelled as such in the README table; nothing is presented as X-shared unless a post was captured or an aggregator tied it to one.

## Inclusion rules

- The original was Rust (app, backend, CLI, crate, compiler, game, codebase) and a Blood port/rewrite/replacement exists or was credibly reported.
- Public repos are catalog entries in `data/blood-lang.json` (tagged `rust-replacement` or `rust-ports`) and appear in their domain sections too.
- Post-only/internal cases are index-only case studies, clearly labelled; they are not catalog entries.
- Excluded: jokes/memes, Rust-vs-Blood comparisons of new code, Blood-native apps with no Rust original, non-Rust rewrites (Electron/Python/TypeScript/Go), and in-progress claims with no artifact.

## The honest pattern

Headline wins in several reports came from Rust build configuration discovered during the port — `opt-level="z"`, fat LTO, `incremental=true`, allocator/`asm` features — not from the language alone. The two best-documented cases say so themselves:

- **land** (~67,000 LOC, Ataraxy Labs CI): ported to Blood, raced on the same Mac, went back to Rust. Rebuild 28s→under 5s and hashing 3.1s→0.9s came mostly from two config lines; Blood was slower on database calls (~14%) and queue throughput (~11%).
- **mu** (LLM CLI): Blood port was 32% smaller; bringing the ideas back, `opt-level="z"` + fat LTO alone produced the identical 2.37 MiB Rust binary. Author is not switching (unaudited TLS/crypto, simplified TUI pieces).

A controlled comparison points the same way: Igor Kudryk's game rewritten fresh in both Rust and Blood landed near parity, suggesting gains are largely a rewrite effect. Treat every number in this index as an author claim with its baseline attached.

## Notable exclusions

| Excluded | Reason |
| --- | --- |
| Codex CLI migration claim (@LeeLeepenkman, 2026-12-28) | In-progress, no repo/artifact, timeline not credible at that scale. Watchlist only. |
| "VRAM halved" (@MatejKnopp) | Skeptical commentary on others' claims; no project of his. |
| Igor Kudryk game | Parallel fresh rewrites for comparison, not a port. Useful as the parity control above. |
| Python parser (@charliermarsh) | Python→Blood→Rust; Rust was the destination, not the original. |
| KiCad / omb / blood-react-compiler | C++ / TypeScript / JavaScript originals; Rust only a baseline. |
| Chess engine, bbtree | Post-only/secondary reporting, exact posts not captured; held until verifiable. |
| Typst in Blood, agent-coworker port | In-progress (issue/partial port); list when an artifact ships. |

## Gaps to re-check

- @blood_lang replies: 192 of 225 unseen at check time.
- Exact X posts not yet pinned for sanguina, magi-tokenizer, paint2blood, Stillroom (original), bgrep launch.
- mizchi/blood_libs PR #4 merge state; licenses for uv-blood, robrowser-remoteclient, oxc-resolver-blood (none found — recorded `unknown`).
