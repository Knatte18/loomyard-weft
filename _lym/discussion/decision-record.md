## Goal

```markdown
## Seen

lang-rust-row (0a0c9b06d) left the `rust` row on the `whole` scope kind, so a computed, `--base` or `--card` gate call runs every tier whole.

## Build

Scope a Rust tier run to the crates a change touches and those depending on them, read from `cargo metadata`.

- Add a scope kind for it in `internal/gatecli/scopekind.go` and name it in the `rust` row.
- Update the Rust preset's tier command to take the targets, and `docs/rust-hub.md`.

## Not in this task

Scoping by plan glyphs, as Go's scoper does, waits on a Rust grammar in quarry.
The `rust` row names no glyph alphabet, since quarry parses no Rust.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ambiguous-package-selector-fails-tier (class design, severity MEDIUM, open in rounds 1)
  - gate-template-says-rust-scoper-runs-whole (class consistency, severity MEDIUM, open in rounds 1)
  - keptpaths-drops-module-dir-named-target (class design, severity MEDIUM, open in rounds 1)
  - narrowed-tier-way-forward-shrinks-run (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
