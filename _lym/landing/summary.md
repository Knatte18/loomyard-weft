# KDE desktops: keep homes across restarts and retile when windows close

Window placement under KDE Plasma lost track of where windows belonged.
A home desktop was remembered by KWin's id alone, so new ids after a reboot dropped it.
A placement that gave up left the window on the active desktop.
Browsers and editors counted toward a desktop being full, and closing a window left a hole in the grid.
All of this applies where `desktop.window_placement` is on; the default stays `off`.

What changes:

- **Homes survive new desktop ids.**
  A home is remembered by id, name and position, and is found by id, else by a name only one desktop has, else by position.
- **Missing desktops are created.**
  This happens for a home that stood past the last desktop, for a `next` count past the last desktop,
  and when every desktop from the window's start on is full.
  `lym machine start` gets this through the placement of each window it opens.
- **Placement retries.**
  A window that does not show, or a lock that stays taken, is tried again a few times.
- **A better stand-in anchor.**
  When the parent's place is not known, the window counts from the desktop the parent's window is on,
  else the parent's home, else the current desktop.
- **Only the hub's own windows count.**
  The grid has the fewest rows that hold those windows, with equal columns in each row, so a zone may stay empty.
  One window fills the screen and two take half each.
  The fixed limits of 5 columns and 2 rows are gone.
  `desktop.tiling.min_tile_width` and `min_tile_height` alone say when a desktop is full.
- **A desktop is retiled when a placed window closes.**
- **`desktop.window_command` no longer runs for a window moved into a grid**, since it could move the window off it.
  It still runs for a window left where it opened and under mode `off`.
- **`lym reed retile`** gives zones to the hub's windows only, and finds homes by the same id, name and position rule.

## Design decisions

- "The hub's own windows" means those named in this hub's places file, not every `lym` window on the machine.
- The close watch is a detached `lym reed watch-window` process, one per window placed and recorded in a grid.
  It is started through an intermediate that exits at once, so the end of a run does not take it along.
  It is registered under the hub with the new `window-watch` role, which ending a subject spares.
  It polls the window's process from one second, doubling to eight.
- The watch reads the desktop config from the prime worktree, because the window's worktree may be gone by then.
- Desktops are created and then planned over under one hold of the placement lock,
  so no other placement fills them first.
- `places.json` gains `homeName` and `homeNumber`.
  An entry without them is matched by id only until a placement or retile records them.

## To check by hand

None of this was tried by hand on a Plasma session.

- Reboot, run `lym machine start`, and check that missing desktops come back and each window lands on its home.
- With `desktop.window_placement` set to `next`, open runs from an orch window,
  and check that they land on the desktop after it and tile by their number.
- Close one of them and check that the rest of that desktop is retiled.
- Another hub's `lym` windows lose their zones on a shared desktop
  (`hubWindowsOn` in `internal/kwinplace/planner.go`, `hubWindowIDs` in `internal/kwinplace/retile.go`).
  A placement or retile counts and tiles only its own hub's windows,
  while `internal/kwinplace/apply.js` unmanages every window on the target desktop before it tiles the told zones.
  Decide whether other hubs' windows should count as `lym`'s own.

## Merge danger

**Door:** one-way
**Blast radius:** kwinplace

`places.json` gains two keys that another `lym` binary reads and rewrites.
A revert leaves them in the file, since a rewrite keeps keys its type does not declare, and they can go stale.
