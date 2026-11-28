# Add `lym reed retile` to put a hub's windows back in their zones

A terminal window is placed on its KDE desktop and zone only when it opens.
A window the operator drags out of its zone, or one KWin moves on its own (seen with two screens), stays out of place until it is opened again.
`lym reed retile` puts every open window of the hub back where window placement remembers it, run by hand from any worktree of the hub.

## What it does

`Flow.Retile` in `internal/kwinplace` takes the same placement lock an opening placement takes, queries KWin once, and plans one grid per home desktop:

- the hub's windows homed on that desktop come first, in their remembered order keys;
- the desktop's other windows follow as they stand, and a window of no hub's entry is never moved off its desktop;
- a hub window that sits on the desktop but is homed elsewhere is left out of that grid and moved to its own home.

Each grid is built through the existing apply script, and a desktop whose tiles already hold its windows in that order is left untouched.
A window stays where it is, and the report names why, when:

- its placement is still running;
- window placement is off for its worktree, or its mode cannot be read;
- it is minimized;
- it has no home desktop, or its home is no longer a desktop;
- its home has no zone left once the desktop's other windows are counted.

An apply that fails leaves only that desktop's windows unplaced, naming the failure; the other desktops are still retiled.
The windows put back are recorded as last seen on their home, and no home or order key changes.

The verb's envelope lists `retiled`, `in_place` and `not_placed` (each with its `reason`).
It refuses outside a hub, and outside a KDE Plasma 6 Wayland session that has `qdbus6`, `journalctl` and `kscreen-doctor`.

## Design decisions

- **Home and scope.** The verb lives in `reed` beside `window` and the placement child, and covers the whole hub, since the places file is kept per hub.
  It skips the reed pre-run and resolves its own location, so a `reed.yaml` that fails to load cannot stop it.
- **No desktop-bar button ships with it.** A `desktop.yaml` button entry with `run: lym reed retile` adds one where the operator wants it.
- **The apply order moves a list.** `ApplyOrder.Placed` becomes `ApplyOrder.Moved`, and `apply.js` moves each window named there, so one apply puts a whole desktop back.
  An opening placement passes its one window as a one-item list.
- **Per-worktree mode is honoured.** The mode lookup `place-window` used moves into `windowPlacementMode`, which both verbs call.
  Its error texts drop the trailing "then open the window again".
- **Rehoming is unchanged.** A window moved by hand takes the desktop it sits on as its home at the next placement of any window, as before.
  If another window was placed after the drift, retile leaves the drifted window where it was moved.

## Tests

`TestFlow_Retile` drives the retile over the flow harness's hand-built snapshots: a drifted window going back, a standing grid left alone, a grid out of order rebuilt, a window homed elsewhere leaving a desktop's grid, every reason a window is left, a full home, a failed apply, a held lock and an unsupported tiling setup.
`TestApplyScript_AddressesWindowsByInternalID` now pins the `moved` list in the script's input.
The real-desktop contract test of the apply script is run by hand and was not run for this change.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
