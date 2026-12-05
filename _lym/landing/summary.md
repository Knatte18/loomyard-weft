# Plan a window's desktop before launch when its parent has no place

A terminal window counted from its parent's desktop opened on the active desktop.
It moved to its own desktop and tile only about ten seconds later, and stayed there if that later placement failed.

## Cause

`Flow.ArmDesktop` plans a window's desktop before launch and loads the KWin script that puts the window there as KWin adds it.
When the parent's entry in the places file was absent or not yet settled, it logged "planned once it shows" and returned without loading the script.
The window then opened wherever KWin put it, on the active desktop.
The placement that follows the launch waited up to ten seconds for the parent, fell back to a stand-in anchor and only then moved the window.

A parent whose window was never placed, such as a prime window opened by hand, never gets an entry.
Every window counted from such a parent therefore missed the pre-launch path.
The machine's own logs show this for each recent run window:
the arm verb ended with no script loaded, and the placement then gave up on the parent ("the places file holds no entry of \"loomyard\"") and moved the window.

## Change

When the parent's place is not known, `ArmDesktop` now waits for it within bounds that hold the launch back only briefly:
three seconds for an entry that is not settled yet, and one second for a parent with no entry.
Once the parent's entry settles, it queries KWin again, since the parent's window may have moved, and anchors on the parent's place.
When the place is still not known, it counts from the same stand-in anchor the placement falls back to:
the parent's window found by its entry or its title, the parent's home, the first desktop that is home to a counted window of the hub, or the current desktop.
The plan carries the stand-in's counted and fallback flags, as the placement's own plan does,
and the log line before launch now names the anchor and where it came from.
A wait that gives up is logged with its reason.

The package doc states the new rule.

## Design decisions

- The pre-launch path reuses `awaitParent` and `StandInAnchor` with shorter bounds rather than a second rule for choosing a fallback desktop.
  The placement after launch therefore plans the same desktop in the usual case and only snaps the window into its tile.
  When the plans differ, for instance because the operator switched desktops meanwhile, the placement moves the window as before.
- The bounds fit inside the time the arm verb gives its plan and load.
  A wait that outlasts the budget fails the arm, which is logged, and the window is placed once it shows as before.
- Arm failures were already logged by the arm verb and its caller.
  No log was added for a loaded script that misses the window, since the logs showed the script was never loaded in the reported cases.

## Tests

`TestFlow_ArmDesktop` replaces the row that pinned "a parent whose place is not known arms nothing" with three rows:
a parent that settles during the wait anchors where its window now stands, which also shows that KWin is queried again;
a parent that never settles counts from the stand-in;
and a parent with no entry is found by its window's title.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
