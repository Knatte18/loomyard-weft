# kwinplace: count a tile taken when an untiled window covers it

A placed window could land on top of another window that stood over a tile without KWin holding it there.
This happens after a desktop's tiling changes, for example from two tiles to four: the window that was in the old tile stays put, but no tile's `windows` list names it.
`freeTiles` counted a tile taken only through that list, so the covered tile read as free.

## What changes

- `freeTiles` in `internal/kwinplace/snapshot.go` also counts a tile taken when an open, non-minimized window on that desktop, held in no tile, overlaps more than half of the tile's absolute geometry.
  Window frames and tile geometry are both absolute, so a window on another output covers no tile of the tiling output.
- `freeTiles` takes a set of windows the caller is about to snap, and those windows cover nothing.
  Without this, a window could push itself out of the tile it stands over:
  - the newly opened window, which the arm script has already moved onto its target desktop, untiled;
  - a retile's window going home that sits untiled on that home;
  - a seated window, which is untiled by definition.
- `PlanInput` gains `Window`, the placed window's internal id, which the placement passes and the pre-launch plan leaves empty.
- The planner, the retile's home pass and the seating pass all use the same rule.
- The package doc's rule for a free tile states the cover rule.

## Design decisions

- "More than half" is strict: a window over exactly half of two tiles leaves both free.
- "Held in no tile" means no tile of any desktop on the tiling output holds the window, since a held window already counts in its own tile.
- A window a retile or seating finds no free tile for is still excluded from covering on that pass.
  It stays where it was, so another window may be snapped under it.
  The next pass counts it again, because it is no longer being moved.

## Tests

- `TestPlan` gains rows for each of these:
  - a covered tile reads as taken;
  - a window over half of two tiles leaves both free;
  - a minimized window covers nothing;
  - a window on another desktop covers nothing;
  - a window that a tile holds covers no other tile;
  - the placed window covers no tile.
- `TestFlow_SeatUntiled` and `TestFlow_Retile` each gain a case where the hub window takes the tile it stands over and skips a tile another window covers.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
