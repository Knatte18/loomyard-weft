# Count a tile taken when an untiled window covers it

Window placement could put a window on top of another one.
`freeTiles` counted a tile taken only when the tile's `windows` list named an open window.
KWin can stop holding a window in a tile when the desktop's tiling changes, and that tile then read as free.

A tile is now also taken when an open, non-minimized window that no tile holds overlaps more than half of its area.
The window must be on the tiling output and on the tile's desktop; a window on every desktop counts on each.
Placement, retile and the seating of untiled windows follow this rule.
The `kwinplace` package doc and the `retile` help state it.

A maximized or fullscreen window that no tile holds covers every tile of its desktop,
so that desktop reads as full and new windows pass on to a later one.

## Design decisions

- A window about to be moved does not cover tiles: the placed window in `Plan`, and the candidates in `planSeats` and `planRetile`.
- A candidate that gets no tile stays where it is, so `planSeats` and `planRetile` plan again with it covering tiles.
- A window never covers a tile for itself (`firstFreeTileFor`).
  So a retile can give a window the tile it stands over ahead of an earlier order key, when no other is left for it.
- A window assigned to another output does not count, even when its frame spills over a tile on the tiling output.

## To check by hand

- Nothing here was tried on a live KWin session.
  Stand an untiled window that is not the hub's over a tile, then place a window and run a retile,
  and see that neither lands on it.
- Check that KWin reports a window on all desktops with an empty `desktops` list.
  `freeTiles` (`internal/kwinplace/snapshot.go`) relies on that to let such a window cover tiles on each desktop.
- Check that a hub window left untiled for want of a free tile has no other window put over it,
  in `planSeats` (`internal/kwinplace/seat.go`) and `planRetile` (`internal/kwinplace/retile.go`).
  The exemption for windows about to be moved must not reach it; tests cover this on constructed snapshots only.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
