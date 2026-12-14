# Count a tile taken when an untiled window covers it

`kwinplace-untiled-window-covers` · Task · bug, termwindow · starting · Worktree-Create

Depends on: [`kwinplace-log-placed-outcome`](design-kwinplace-log-placed-outcome.md)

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
