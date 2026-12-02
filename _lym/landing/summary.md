# Count a window with an unknown parent from the hub's first home

A task window opened on desktop B4 while B3, where the hub's other task windows live, still had room.
Placement counts a window from its parent's desktop.
Under the `next` mode the count steps one desktop past that anchor.

The parent was the orchestrator's window, and its place could not be found.
It has no entry in the places file, and its Konsole caption no longer holds the title it opened with,
since its shell has retitled it (a recorded query shows it as `loomyard : tmux: client — Konsole`).
`StandInAnchor` then fell back to the current desktop, which is whatever the operator happens to be viewing.
With the operator on B3, `next` stepped past it, and the window went to B4 whatever room B3 had.

## Changes

- `internal/kwinplace/planner.go`: `StandInAnchor` returns a `StandIn`: the desktop, whether the mode has already counted to it, and where it came from.
  After the parent's shown window and the parent's home, and before the current desktop,
  it now takes the first desktop, in position order, that is home to a window of the hub.
  That desktop is one the mode already counted to from the parent, so `Plan` takes no step from it.
  `PlanInput` gains `AnchorCounted` for this.
  `Plan` starts at that desktop and fills it, passing on only once it is full.
  `Placement` gains `Reason`, naming the desktop the plan started at, the full desktops it passed, and the room on the target.
- `internal/kwinplace/flow.go`: every plan logs its mode, its anchor, where the anchor came from, the target and the reason.
  It passes the stand-in's `Counted` on to the plan.
- `internal/kwinplace/snapshot.go`: `desktopLabel` names a desktop by its name for the log, else by its id.
- `internal/reedcli/placewindowchild.go`: the placement child writes its trace among the logs of the window's worktree, not the hub's.
  So a run's own logs, and their archive after teardown, show where its window went and why.
  A worktree that does not resolve keeps its trace among the hub's logs.
- `internal/kwinplace/doc.go`: the stand-in order and the placement log are documented.

## Design decisions

- The hub's first home stands in only after the parent's window and home, so a parent that can be found still decides.
  A hub with no homed window keeps the old fallback, the current desktop, still stepped by `next`.
- The first home is taken over the whole hub's places, not only windows of the same parent.
  A parent whose place stays unknown is in practice the prime's orchestrator, and every other parent's window has an entry and a place.
- The reason text is read only by people, in the log, so tests compare plans with it cleared.

## Tests

- `TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` runs a whole placement over a recorded KWin query from Neve.
  In that query B3's grid holds three tiled windows and one empty zone, on a screen that takes four.
  The recorded orchestrator's window is retitled, and the operator is taken to view B3.
  The window is placed on B3 in the fourth zone.
  The old stand-in was the current desktop, B3, which `next` stepped past to B4.
- `TestStandInAnchor` gains rows for the hub's first home with no parent entry, and with a parent that has neither window nor home.
  Each row also checks whether the mode takes a step.
- `TestRecordings_PlanPassesADesktopOverCapacity` now expects the stand-in to be B3, counted.
  B3 is full there, so the window still goes to B4.
- `TestPlaceWindowChild` reads the refusal warnings from the window's worktree logs.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
