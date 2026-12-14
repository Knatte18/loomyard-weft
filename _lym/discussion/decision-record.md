## Goal

```markdown
## Idea

Scope a Rust tier run by the plan's glyphs, as Go's scoper does.

## Ready in quarry

Quarry v0.8.0 (tag on 2384a24) parses Rust:
`.rs` files take `glyph.Parse`, `Resolve`, `EncloseAt`, `DeltaGit` and `Name` with `--lang rust`,
and the new kind constant `quarry.KindMacro` names a macro.
Its round trip over ripgrep at 3e85c6c passed with no lossy files.
lym takes v0.8.0 as part of this work.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-14): Formatters leave testdata fixtures alone

Decision: In internal/sourceformat/format.go give every formatter kind the underTestdata skip that FormatterGoFormat has, so the format step leaves any file under a testdata directory alone, the new Rust fixtures under internal/planglyph/testdata included. No rustfmt is needed on a machine whose hub only carries Rust fixtures.

Rationale: The Darn-Write gate failed because Neve has no rustfmt on PATH and the format step tried to format the run's Rust fixtures. A fixture's bytes are what a test reads, the reason Go files under testdata are already skipped, and that reason holds for every language.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
