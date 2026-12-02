## Goal

```markdown
## Seen

On Neve, 2026-11-30 at about 19:36, `tier-result-cache-back` started and its Open-Window row opened the run's terminal window on virtual desktop B4, although B3 had plenty of free room (operator).
The run's trace logs in its task worktree carry no line on which desktop was chosen or why.

On 2026-12-01 the operator saw it again and found the placement unreliable enough to turn it off:
the prime's `beam.window_placement` is now `off`, so a new window opens where KWin puts it and `desktop.window_command` (the operator's own tiling script) places it, as before placement.

## Idea

Find why the placement skipped B3: the desktop choice in `internal/kwinplace` (planner, spill) and `internal/termwindow`,
and the grid count against `desktop.tiling`'s minimum tile size.
Fill the first desktop with room before spilling to the next, with a test over a recorded desktop layout that has room,
and log the placement's choice and its reason in the run's trace.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - first-hub-home-counts-unplaced-entries (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
