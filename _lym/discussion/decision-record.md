## Goal

```markdown
## Seen (2026-12-05, board tidy after area-host-exits landed as 9f6480156)

`area-host-exits` places windows with the built-in `window_placement`, which is `off`,
so `lym area place-window` records the window without moving it,
while the `closed-area` decision record's D13 says the placement child places the window.
The checks that need a live Konsole and KDE session are not automated.

## Idea

Turn placement on for a window placed through the area, or state in D13's place that it stays off, and say how the live check is run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-two-way (class consistency, severity MEDIUM, open in rounds 1)
  - placement-mode-source-unpinned (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
