# Window placement overfills a desktop, leaves windows untiled and skips a desktop with room

`kwinplace-overfull-loose-windows` · Task · bug, desktop, termwindow · draft

Depends on: [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md)

## Seen (2026-11-30, Neve, operator)

- Desktop B3 showed three windows tiled 1x3 and two more lym windows loose beside them, not snapped to any zone.
- One run window sat on B4.
- The run window that spawned next (`p0-is-the-hub-beam-value`, about 12:37 +01:00) went to B4 while B3 had room.

The hub's `_bolt/.lym/window-places/places.json` at the time gave six live worktrees B3 (`homeNumber` 4) as their home:
`fabric-core-pull-replay`, `farm-core-connect`, `ahead-await-merge`, `tmuxrec-leftover-reedcli-procs`, `batten-corrupt-object-error` and `kwinplace-shared-desktop-hubs` (order keys 0 to 5).
The last of them was homed on B3 at 12:31, when five of the others were already there.
`p0-is-the-hub-beam-value` and the landed `darn-asks-parent-deferred-428132` have no home and B4 as their last desktop.

## Not established

- The screen's capacity under `MinTileWidth`/`MinTileHeight`, so whether B3 was full by the planner's count.
- Why `Plan` put a sixth window on B3 while it later judged B3 too full for the next one, and why `apply.js` tiled only three of the windows on B3.
- One suspect: `hubWindowsOn` and `Window.Matches` count a window only when PID and title match its places entry, so a window whose title changed is not counted, and the desktop looks emptier than it is.

## Idea

Reproduce from a recorded KWin snapshot of this state and fix the planner and `apply.js` so that a desktop never holds more lym windows than its grid tiles, every lym window on a desktop sits in a zone, and a new window goes to the first desktop from its anchor with room.
