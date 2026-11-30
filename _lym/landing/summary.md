# KDE placement: homes survive reboots, grids count only hub windows

Window placement on KDE Plasma lost each worktree's desktop across a restart, spilled run windows onto the wrong desktop, and left a desktop's grid stale after a window closed.
This change fixes all three in `internal/kwinplace`, and wires a new close watch through `internal/reedcli`.

## What changes

**Homes outlive new desktop ids.**
A places entry now remembers its home desktop's name and position (`homeName`, `homeNumber`) beside its id.
When KWin no longer has the id, as after a reboot that recreated the desktops, the home is found by its unique name, else by its position.
Every placement writes back the ids, names and positions its query shows, so older entries gain a name and position on the next placement.
A home that stood past the last desktop is created again before the window is placed.
So is the desktop `next` counts to when the parent sits on the last desktop.
Both go through a new KWin script, `desktops.js`, which calls `workspace.createDesktop`.
The planner names the desktops to create in `Placement.Create`; the flow creates them, queries again and plans again, once.

**Only the hub's windows count, and the grid fits their number.**
A desktop's grid now holds only windows that an entry of the hub's places file names.
A browser, an editor or another hub's window on the desktop takes no zone and no room.
The fixed cap of five columns by two rows is gone.
`Capacity` is bounded only by `desktop.tiling.min_tile_width` and `min_tile_height`.
`GridFor` spreads the windows over the fewest rows that fit within the screen's columns, so two windows take half the screen each.
A desktop is full when one more window would need a zone smaller than the smallest tile, and a window then goes on to the next desktop as before.
The retile counts the same way.

**A failed placement tries again instead of staying on the active desktop.**
A placement whose window did not show within its wait, or whose placement lock stayed taken, is tried again: three attempts, five seconds apart.
The parent wait keeps one bound across attempts.
When the parent's place is still unknown at that bound, the window counts from a stand-in anchor.
That anchor is the desktop KWin shows the parent's window on, else the parent's home, else the current desktop.
Before, it was always the current desktop.

**A desktop retiles when a window closes.**
After the placement child puts a window in a grid, it starts the hidden reed verb `watch-window`.
The verb waits for the window's process to end, looking from one second and doubling to eight while it lives.
It then rebuilds, under the placement lock, the grid of the desktop the window was last on, around the hub's windows still there.
It is registered under `runproc.HubOwner` with the new role `window-watch`, so a run's teardown does not end it before the run's window closes.
`kwinplace.Flow.Regrid` does the rebuild; it leaves a desktop alone that is gone, holds no window to grid, or whose grid already stands so.

## Design decisions

- Resolution by position can rehome a window whose desktop an operator removed by hand onto the desktop that took its position.
  Before, such a home was forgotten.
  Name comes first, so this applies only when no remaining desktop carries the old name.
- Missing desktops are created by every placement, not only by `lym machine start`.
  The windows that start opens go through the same placement child, so restart gets the behaviour, and a window opened later with a missing home gets it too.
- "The hub's own windows" means the windows of this hub's places entries.
  Other hubs' windows count as foreign, which is what the grid can order by key.
- Only a missing window and a busy lock are retried.
  An unsupported KWin, a missing output or a failed apply fails as before.
- The machine default `desktop.window_placement: off` is unchanged.
  A machine that wants windows placed sets `same` or `next`.
- `desktop.window_command`, which runs after placement, is the machine's own command and is left as it is.
- The watch runs only for a window that was put in a grid.
  A window left where it opened, or one whose mode is `off`, gets no watch.

## Tests

- `TestPlan` gains cases for windows of no hub taking no room, homes found by name and by position, homes and next desktops created past the last desktop, and a home full of foreign windows not overflowing.
- `TestCapacityAndGrid` pins grids past the old cap.
- `TestStandInAnchor` and `TestUpdatePlaces_HomesFollowTheirDesktops` are new.
- The flow tests cover a window that shows on a later attempt, a window that never shows across every attempt, a gone home created again, the run desktop created past the last one, a stand-in anchor on the parent's shown window, and `WhenPlaced` running only for a placed window.
- `watch_test.go` covers the close wait's back-off, an entry that took a newer window, a cancel, and the regrid's grid, standing grid and gone desktop.
- The retile cases that used foreign windows to fill a desktop now fill it with hub windows whose mode is `off`.
- `TestContract_TheRealKWinCreatesADesktop` drives a live KWin session, creating a desktop past the last one and removing it.
  It runs only by hand on a Plasma 6 session and has not been run, so `workspace.createDesktop` is unconfirmed on a live session.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace

The places file gains two keys that an older binary ignores, and nothing is deleted.
If the change is wrong, terminal windows land on the wrong desktop or are left where they opened.
The new watch processes end on their own once their windows close.
