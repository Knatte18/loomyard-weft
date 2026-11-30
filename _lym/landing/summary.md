# Anchor on the parent's titled window when the parent has no entry

A worktree's window under mode `next` goes to the first desktop with room after its parent window's desktop.
The prime's window is often opened without placement, so the places file holds no entry of it.
Every window whose parent is the prime then waited out the short absent-parent wait,
and the stand-in anchor fell to the desktop the operator was viewing.
Mode `next` then stepped one past that desktop.

The result was the reported layout.
On a 2560×1440 tiling output with the default 500×600 smallest tile, a desktop takes 5×2 windows, so the shared desktop was never full.
Windows landed wherever the operator happened to look.
One went to the desktop after the one the operator was viewing, skipping a desktop with room.
Others landed on the prime window's own desktop, and the operator moved them off by hand to where they belonged.
KWin leaves a window moved by hand outside its new desktop's zones, and no placement targeted that desktop to grid them again.

## Change

- `kwinplace.Request` gains `ParentTitle`, the title the parent's window opens with.
  The `place-window` child sets it from the console window title of the parent worktree.
- `StandInAnchor` takes that title.
  When the places file holds no entry of the parent, the anchor is the desktop of the one Konsole window whose caption holds it.
  With no such window, or more than one, the current desktop still stands in.
  A parent with an entry anchors as before.
- A window placed from such an anchor still takes no home, as with every stand-in anchor.

With the anchor on the prime window's desktop, mode `next` counts from the desktop after it.
The first one with room is the target.
Placing there rebuilds that desktop's grid with every window of the hub on it, including any sitting loose.

## Design decisions

- The parent's window is found by its title only while the parent has no entry.
  An entry's own PID and title stay the stronger match, and its home still outranks the current desktop.
- The title match requires exactly one Konsole window, so a title that two windows share never picks a desktop.
- The prime window's title names the root project and does not change.
  Any other parent's title carries handles that may have changed since its window opened.
  Such a parent with no entry then finds no window and falls back as before.
- A window whose caption changed after launch would go uncounted on its desktop.
  Captions are fixed at launch through Konsole's `tabtitle` profile property, so the counting is left as it is.

## Not covered

- A window moved by hand onto a desktop sits outside that desktop's zones
  until a placement targets the desktop, a window there closes, or `lym reed retile` runs.
- The prime's window still gets no places entry when it was opened without placement.

## Tests

- `TestStandInAnchor` gains rows for a parent with no entry: one titled Konsole window, none, two, and a titled window that is not Konsole.
- `TestFlow_Place` gains `NextFromAParentWithNoEntryCountsFromItsTitledWindow`.
  The operator views d2, which holds two of the hub's windows loose, and the parent's titled window is on d1.
  The window goes to d2, and the grid holds all three windows.
- `TestPlacementRequest` checks that a task's request carries the prime window's root title and the prime's request carries none.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
