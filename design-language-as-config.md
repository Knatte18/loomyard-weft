# Adding a language is one config entry plus quarry's glyph alphabet

`language-as-config` · Task · sketch, gate, farm, parsers, loom, quarry, config · starting · Worktree-Create

Decision record: [Sketch](decision-language-as-config.md)

## Seen

Python support took seven tasks across the scoper, the test counter, red-first, the farm toolchain, farm dependencies, plan glyphs and docs.
Go and C#/.NET are each written into several of these places by hand, so every new language touches all of them.

## Operator decision (2026-12-05)

Adding a language is about one config entry, plus the glyph alphabet quarry supplies for it.
No further Python work runs until this design exists.

## Idea

One language descriptor, data and not code, that every language-aware part of lym reads:
file extensions, the test command, the result format (JUnit XML or another named parser), the impact rule the scoper applies,
how red-first runs the base's code under the head's tests, the toolchain and dependency spec the farm installs from,
and the quarry alphabet for plan glyphs.
Go, C#/.NET and Python become three entries of it; code stays only for what no descriptor field can say, behind one adapter seam.

## Open

- Which parts can be pure data, and which need a small per-language adapter in code.
- Where the descriptor lives: shipped with lym, in the hub's config, or both with a hub override.
- How the drafted python tasks are rewritten against it.
