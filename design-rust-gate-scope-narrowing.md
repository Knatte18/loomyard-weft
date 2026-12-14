# Narrow Rust gate scope by cargo metadata

`rust-gate-scope-narrowing` · Task · enhancement, gate, quarry

Depends on: [`farm-two-machine-builds`](design-farm-two-machine-builds.md), [`gate-runs-view`](design-gate-runs-view.md), [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md), [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md), [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md), [`farm-rust-support`](design-farm-rust-support.md)

## Seen

lang-rust-row (0a0c9b06d) left the `rust` row on the `whole` scope kind, so a computed, `--base` or `--card` gate call runs every tier whole.

## Build

Scope a Rust tier run to the crates a change touches and those depending on them, read from `cargo metadata`.

- Add a scope kind for it in `internal/gatecli/scopekind.go` and name it in the `rust` row.
- Update the Rust preset's tier command to take the targets, and `docs/rust-hub.md`.

## Not in this task

Scoping by plan glyphs, as Go's scoper does, waits on a Rust grammar in quarry.
The `rust` row names no glyph alphabet, since quarry parses no Rust.
