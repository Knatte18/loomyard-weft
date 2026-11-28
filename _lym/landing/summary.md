# Add `lym reed retile` to put a hub's windows back in their zones

Window placement acts only when a window opens.
A window dragged out of its zone, or moved by KWin on its own, stays out of place until it is opened again.
`lym reed retile`, run by hand, puts every open, remembered terminal window of the hub holding the cwd
back on its home desktop, tiled in its zone.
Its envelope lists the windows `retiled`, `in_place` and `not_placed`, with a reason for each of the last.
It runs only from a terminal of the KDE Plasma 6 Wayland session the windows are on.

## Design

- The verb covers the whole hub, not one worktree, and no desktop-bar button runs it.
- It holds the placement lock from its query through its applies, and uses the same apply script as the opening placement.
- Each home desktop's grid holds the hub's windows homed there first, in order-key order,
  then that desktop's other windows as they stand.
  Those other windows, other programs' and other hubs' among them, can change zone and size.
  Only this hub's remembered windows are ever moved to another desktop.
- A desktop whose grid already stands as it would be built is left untouched.
  A one-zone grid is the exception: it is always built again, and its window is listed under `retiled`.
- A window stays where it is when its placement is still running, its worktree's mode is off or cannot be read,
  it is minimized, it has no existing home desktop, or its home has no zone left.
  On a full home, windows already sitting there keep their zones over ones coming in.
- A window counts as retiled only when KWin's apply report shows it on its home desktop alone.
  A window that did not get there is put back into the rebuilt grid of the desktop it sits on, while that grid has a zone.
- No home or order key changes; only the last-seen desktop and output are recorded.
  A window moved by hand that a later placement has rehomed therefore stays where it was moved.
- A context that ends during the applies returns the partial report,
  and the error envelope keeps its lists.

Existing code that changes:

- `ApplyOrder.Placed` becomes the list `Moved`, so one apply can move several windows.
  `apply.js` is embedded and filled in-process, so no other binary reads the key.
- `place-window`'s mode lookup moves into `windowPlacementMode`, shared with the verb.
  Its error for a settings chain that cannot be resolved no longer ends with "then open the window again".
- The `reed` group's pre-run is skipped for `retile`, so a `reed.yaml` that fails to load cannot stop it.

## To check by hand

- Run `lym reed retile` in a live Plasma session with windows dragged out of their zones, including on two screens.
- The real-KWin apply test now moves two windows in one apply; it has been compiled but not run:
  `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAppliesAsRecorded`.
  It replaces a desktop's grid.

Points to confirm in the code:

- **Open decision:** the verb is meant to move only the hub's windows,
  yet rebuilding a home grid also re-zones and resizes other windows on that desktop
  (`planRetile` in `internal/kwinplace/retile.go`).
  The code accepts this, as the opening placement does; the alternative is to leave such desktops untouched.
- A window trimmed from a full home counts among the windows of the desktop it sits on,
  and all homes are trimmed before any grid is built (`planRetile`).
- A window left behind by a failed apply is put back by rebuilding the grid of the desktop it sits on (`Flow.putBack`).
- Tests of the verb cover its mode lookup and its refusal outside a hub (`internal/reedcli/retile.go`).
  The success envelope's keys and the pre-run skip inside a hub have no direct test.

## Merge danger

**Door:** two-way
**Blast radius:** window-placement
