# KDE windows open on their target desktop and fill the tiling set there

Window placement on KDE Plasma had two faults.
A Konsole window opened on the active desktop and was moved to its target desktop only after it showed.
And `internal/kwinplace` built each desktop's tiling itself, one zone per lym window over the fewest rows,
tearing down and splitting the root tile at every placement,
so each new window resized the others and the layout set on a desktop was lost.

## What changes

**The tiling that stands is filled, never built.**
Each desktop's tiling is set in KWin and varies per desktop.
A desktop's tiles are the leaves of its root tile, or the unsplit root tile alone, which is a 1×1 tiling taking one window.
A tile is free when it holds no open, non-minimized window, whoever's it is.
The planner starts where it did (the window's home, else the parent's desktop and the `next` step),
then puts the window into the first free tile, in reading order, of the first desktop from there that has one.
When every desktop from the start on is full, the window goes untiled onto the last desktop and takes no home there,
so the operator sees that the desktops are full and can change a tiling.
`apply.js` loses `buildGrid`: it moves the told windows and snaps them into the told tiles, and never splits, removes or resizes a tile.
`query.js` and `apply.js` report an unsplit root tile as the desktop's one tile.

Gone with the built grids: `Capacity`, `GridFor`, the minimum tile size, desktop creation (`desktops.js`, `CreateDesktops`),
the over-capacity spill and the counting of other hubs' remembered windows, since tile occupancy now counts every window.

**A closed window leaves its tile free.**
The watch started for a window placed in a tile no longer rebuilds the grid of the desktop it left.
Once the window closes it seats the hub's untiled windows:
each goes into the first free tile of the desktop it sits on or a later one, and no tiled window moves.
`lym reed retile` follows the same rule: a window already in a tile of its home stays,
the others homed on a desktop take its free tiles in order-key order,
a window whose home has no free tile is reported as not placed, and the untiled windows are then seated.
Its envelope's `overflowed` list becomes `seated`.

**The window opens on its target desktop.**
Before the launch, the opener runs the hidden `lym reed arm-window` verb and waits for it (bounded at 15 s).
The verb plans the target desktop from the places file, the parent's place and each desktop's free tiles,
and loads `arm.js`, which listens on `workspace.windowAdded`, finds the new Konsole window by its title,
sets its desktop and output as KWin manages it, and unloads itself through D-Bus.
The runner keeps that one script loaded after its report and stops recording it as loaded,
so the next script run does not unload it as a leftover.
The plugin name rides to `place-window` through `--armed`; the placement unloads the script once the window shows,
or when the placement ends, should it still be loaded.
The snap into a tile stays in the placement after the window shows, which plans again under the placement lock.
No script is armed when the mode is off, the planned desktop is the current one,
or the window counts from a parent whose place is not known yet; such a window is moved once it shows, as before.
Both openers arm: `lym reed window` and `lym machine start`.

## Design decisions

- Free means no open, non-minimized window in the tile, not "no lym window".
  A tile the operator filled with another program is taken; a lym window never stacks onto it.
- The pre-launch plan takes no placement lock, so the window verb never waits behind a placement for up to its lock bound.
  The plan is a forecast: the placement after the launch plans again under the lock and moves the window should another placement have taken the last free tile meanwhile.
- The arm script matches by title, not pid, since no process exists before the launch.
  A Konsole window whose caption does not yet hold the title when KWin adds it is watched through `captionChanged` until it does.
- The watch seats every untiled hub window, so the untiled window the full desktops left on the last desktop takes a tile once one frees there.
  No tiled window moves to fill a freed tile.
- `desktop.tiling` is retired, not deleted: a machine override that still holds `tiling.min_tile_width` or `tiling.min_tile_height` loads and is ignored,
  where the machine layer would otherwise refuse the unknown key and stop placement and the window command.

## Open risk

Whether `windowAdded` fires early enough on Plasma 6 Wayland for no frame to show on the active desktop has not been checked against a live session;
the change cannot be exercised here without one.
Should a frame show, the window is still moved there at once by the script, and then snapped by the placement.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
