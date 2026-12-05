## Goal

```markdown
## Seen (board tidy 20261205T120105Z)

`lym report landed --slug landlock-trial-binaries --extract .scratch/rec/landlock-trial-binaries` ran at 99% CPU for over two minutes without creating its directory, and was stopped.
A retry for `old-layout-hub-way-forward`, with the resolved path of `.scratch`, was cut off after 110 seconds with nothing written.
The tidy agent read the archive tags in `loomyard-weft` with git instead.

## Idea

Find the loop or the slow walk in `--extract` and make it finish in seconds on a landed slug, with a test over an archive tag.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - older-derived-slugs-still-slow (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
