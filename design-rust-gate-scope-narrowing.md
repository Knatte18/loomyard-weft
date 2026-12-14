# Narrow Rust gate scope by cargo metadata and plan glyphs

`rust-gate-scope-narrowing` · Note · enhancement, gate, quarry

## Seen

lang-rust-row (0a0c9b06d) left narrowing a Rust gate run to the affected crates, by `cargo metadata` and by plan glyphs, for later.

## Idea

Scope a Rust tier run to the crates a change touches and those depending on them, read from `cargo metadata`, and use the plan's glyphs as Go's scoper does.