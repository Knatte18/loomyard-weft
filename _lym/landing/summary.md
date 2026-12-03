# KDE windows open on their target desktop and fill its existing tiling

A placed terminal window used to show on the active virtual desktop before it was moved.
Every placement also tore down the target desktop's tiles and split them anew,
which resized the other windows and lost the tiling the operator had set in KWin.
Now the desktop is chosen before the launch, and the window goes into a free tile of the tiling that stands there.

## What changes

- A desktop's tiles are the leaves of its root tile, or the root tile alone when it is not split.
  A tile is free when no open, non-minimized window sits in it, whoever's the window is.
- A window takes the first free tile in reading order and passes full desktops.
  When every desktop from its start on is full, it goes untiled onto the last one and takes no home there.
- `internal/kwinplace` no longer builds, splits or resizes tiles, and no longer creates desktops.
  A home that is no longer a desktop is forgotten once the window is placed.
- Mode `next` never counts past the last desktop: from there the window starts on the last desktop.
- A closed window's tile stays free.
  The close watch, the `watch-window` verb, the `window-watch` process role and the move of windows past a desktop's
  capacity are removed.
- Only the target desktop's tiles decide room, so `place-window` and `retile` no longer read other hubs' places.
- `lym reed retile` leaves a window that is in a tile of its home, and puts the others homed there into free tiles
  while there are any.
  It then puts the hub's untiled windows into free tiles on their desktop or a later one,
  and one with no such tile stays where it is.
  It passes over a window that is minimized, whose placement still runs, or whose mode is off or cannot be read.
  Its envelope field `overflowed` is replaced by `seated`.
- The `desktop.tiling.min_tile_width` and `desktop.tiling.min_tile_height` keys are retired.
  A machine file that still holds them loads.

## Design decisions

- The openers (`lym reed window`, `lym machine start`) run a new hidden `reed arm-window` verb before the launch
  and wait for it.
  It plans the desktop and loads `arm.js`, which waits on `workspace.windowAdded`, finds the new Konsole window by title,
  sets its desktop and output, and unloads itself.
- The arm script is the one KWin script that stays loaded after its run.
  The placement unloads it once the window shows or the placement ends, and a failed launch unloads it too.
- The arm verb is killed after 15 s and gives its plan and load 7 s.
  A failed arm is logged, and the window is placed after it shows.
- Nothing is armed when the mode is off, when the planned desktop is the current one,
  or when the window counts from a parent whose place is not yet known.
- The pre-launch plan takes no placement lock.
  The placement after the launch plans again under the lock, moves the window if the target differs, and snaps the tile.
- With `window-watch` gone from the spared roles, a watch process registered by an older binary
  is ended by the hub owner's process end.

## To check by hand

- On Plasma 6 Wayland, open a window planned for another desktop and check that no frame shows on the active desktop.
  Whether `windowAdded` fires early enough for that is not confirmed.
- The tier 3 tests in `internal/kwinplace/contract_test.go` need a live Plasma session and are run by hand;
  run them against the changed `query.js` and `apply.js`.
- Close a placed window and check that no other window moves into its tile; nothing in `internal/kwinplace`
  acts on a close any more.
- With the parent on the last desktop and mode `next`, check that the window takes a free tile there
  instead of going untiled (`Plan` in `internal/kwinplace/planner.go`).

## Merge danger

**Door:** two-way
**Blast radius:** windows
