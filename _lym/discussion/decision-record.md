## Goal

```markdown
## Seen

On osl46 a placed task window landed on top of the orch window in tile 1 of desktop B2.
B2's tiling had gone from 2 tiles to 4, and the orch window stood over tile 1 without KWin holding it in that tile.
`freeTiles` in `internal/kwinplace/snapshot.go` counts a tile taken only when the tile's `windows` list names an open window, so tile 1 read as free.
Once the operator snapped the orch window into tile 1 with KWin's shortcuts, the next window went into tile 2, as planned.

## Design

A tile is also taken when an open, non-minimized window on that desktop and output, held in no tile, covers it:
its frame geometry overlaps more than half of the tile's absolute geometry.
The snapshot already carries each window's `frameGeometry` and each tile's `absoluteGeometry`.
The package doc's rule for a free tile changes with it.
A retile follows the same rule.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - all-desktops-window-never-covers (class design, severity MEDIUM, open in rounds 1)
  - moving-exemption-unseated-window-covered (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
