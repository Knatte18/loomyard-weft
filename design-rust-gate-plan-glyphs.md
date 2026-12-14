# Scope Rust gate runs by plan glyphs

`rust-gate-plan-glyphs` · Task · enhancement, gate, quarry

Depends on: [`rust-gate-scope-narrowing`](design-rust-gate-scope-narrowing.md)

## Idea

Scope a Rust tier run by the plan's glyphs, as Go's scoper does.

## Ready in quarry

Quarry v0.8.0 (tag on 2384a24) parses Rust:
`.rs` files take `glyph.Parse`, `Resolve`, `EncloseAt`, `DeltaGit` and `Name` with `--lang rust`,
and the new kind constant `quarry.KindMacro` names a macro.
Its round trip over ripgrep at 3e85c6c passed with no lossy files.
lym takes v0.8.0 as part of this work.
