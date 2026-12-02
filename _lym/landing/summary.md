# kwinplace: start an unanchored window at the hub's first home

A run's window opened on desktop B4 while B3 had plenty of room.
The placement chose the desktop without leaving any trace of which one or why.

## Cause

This is the mechanism found and fixed, not a confirmed cause of the reported run: its trace carried no line on the choice.

A window counts from its parent's desktop, and the `next` mode steps one desktop past it.
When the parent has no entry in the places file and the wait for it gives up, `StandInAnchor` fell back to the current desktop.
That desktop is wherever the operator happens to look, so `next` stepped past it and could skip a desktop with room.

## What changes

- `StandInAnchor` in `internal/kwinplace/planner.go` returns a `StandIn`: the desktop, where it came from, and whether the mode has already counted to it.
  The order is the parent's window, else the parent's home, else the first desktop that is home to a counted window of the hub, else the current desktop.
- A counted window is an open window, on its home desktop alone, of a non-prime worktree whose mode is `next`.
  Only such a home lies one step past its parent, so `Plan` takes no further step from it (`PlanInput.AnchorCounted`).
  The new `Request.PrimeWorktree` tells the flow which worktree is the prime; `placementRequest` in `internal/reedcli` sets it.
- `Plan` fills the first desktop with room before it spills.
  Its new `Placement.Reason` says where the plan started, which full desktops it passed, and which desktop has room.
- `placeLocked` logs each plan with the worktree, mode, anchor, where the anchor came from, the target desktop and the reason.
  A window that has a home logs no anchor, since the home decided its place.
- The placement child now writes its trace among its worktree's logs rather than the hub's, so a run's logs show where its window went.
  It keeps the hub's logs when the worktree does not resolve.
- `internal/kwinplace/doc.go` describes the stand-in order and the plan log.

## Decisions to review

- The hub's first home is read from open windows, not from the places file alone.
  A closed window keeps its entry, and the prime's window and a `same`-mode window are homed with no step from their parent, so counting them would put a window beside the orchestrator or on an empty stale desktop.
- `countsHome` reads a worktree's settings from disk, so `firstHubHome` asks it after the cheap window checks.
- A shell that retitles the window hides a parent known only by title, and that case still falls through to the next rule.

## To check

- `firstHubHome` in `internal/kwinplace/planner.go` once counted every places entry as a home the mode had counted to.
  A review found this open as `first-hub-home-counts-unplaced-entries`, and later commits narrowed it to open, next-placed, non-prime homes.
  Check by hand that the prime's entry, a `same`-mode entry and an entry with a closed window are each left out.
- Not run by hand: a live KWin session with a hub whose first desktop has room and a parent with no places entry.
  The room test reads the `neve-query-over-capacity` recording, with the current desktop and the places entries set by hand,
  because those are not recorded.
  No recording of a desktop with room exists.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
