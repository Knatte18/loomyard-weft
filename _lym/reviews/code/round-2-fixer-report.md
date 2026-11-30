---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Choice (a) is carried out: windows past a desktop's capacity move to the next desktop with room, and the asked test is added. The move is not made inside gridOrder or Plan, which are left as they were; it is a step of its own (internal/kwinplace/spill.go) shared by placement, retile and the close regrid, since it needs applies on two desktops and Plan returns one. apply.js needs no change."
---

# Round 2 fixer report

**For the run's parent: lym now moves the operator's windows between desktops.**
A placement, `lym reed retile` and the regrid after a window closes move the hub's windows past a desktop's capacity to later desktops, creating desktops when none has room.
This follows the board entry's asks and the review's choice (a).

## Changes

- F1 (`74745aa8d`, reshaped by `2e5cf3391`):
  - `spill.go`: a desktop keeps the windows homed on it first, by order key, then the rest as they stand.
    Only this hub's settled windows of a readable mode that is not off move.
    A moved window keeps its home and order key, and its new desktop is recorded as last seen.
  - Where no later desktop has room, desktops are created.
  - `kwinplace.Request` gains `ModeOf`, set by `placementRequest`.
  - `RetileReport` and the `reed retile` envelope gain `overflowed`.
  - The unverified fact in the review: `planRetile` had no path that moves a window past capacity to another desktop; its `moving` set holds the ids its home grids take.
  - Package doc, retile help and `_lym/landing/summary.md` updated.
    The first bullet of `## Not covered` is gone, replaced by what is still not covered; `lym loom validate-description` passes.
  - `TestRecordings_RetileLeavesNoDesktopOverCapacity` retiles recorded run `fdba7f37b488` and expects four windows zoned on B3 and three on B4.
- Changed test setup: `WindowsLeftWhereTheyAreAreNamed` puts window 6 on d3, since five windows on d1 made it over capacity.
  Its assertions are unchanged.
- Comment-wrap repair (`5f1a9629e`): the round's comment lines that broke inside a sentence now break at sentence ends.
  Only comments changed.

## Red-checks

- With `spill` returning at once: `TestRecordings_RetileLeavesNoDesktopOverCapacity`, `AWindowPastADesktopsCapacityGoesToTheNextWithRoom`, `AWindowPastTheLastDesktopsCapacityGetsANewDesktop`, and the placement and regrid rows as first written, each failed on their applies, report or zones.
- With `ModeOf` answering the machine's mode: `TestPlacementRequest` failed with `ModeOf(task) = "same"; want next`.
- With the retile passing no homing windows: `RoomIsLeftForAWindowOnItsWayHome` failed (window sent to B1, not B2) and `AWindowOnItsWayHomeIsNotMovedOn` failed (a desktop was created).
- With the regrid dropping the busy-lock error: `AMoveThatFindsTheScriptLockTakenFailsTheRegrid` failed with `Regrid() error = <nil>`.
  Its first form passed with the code broken and was narrowed before this check.
- With the spill's grids leaving out windows still being placed: `WindowsPastADesktopsCapacityMoveOnBeforeTheRegrid` failed (1 column, no `w6`).
- With `spillAfterPlacement` returning at once: `WindowsPastADesktopsCapacityMoveOnAfterThePlacement` failed on the missing applies and `LastDesktop`.

Gate: tier 0 and tier 1 passed for `internal/kwinplace` and `internal/reedcli` after the comment-wrap repair.
No live KWin session was driven; the move is tested against fakes and the recording only.

## Self-check

- fix-code-correctness, MEDIUM, a retile moved on windows it was about to take home: fixed.
- fix-proposal, BLOCKING, a moved window took the room of a window on its way home: fixed.
- fix-proposal, BLOCKING, a moved window took the new window's home or first desktop: fixed, the placement now moves windows after placing its own.
- fix-proposal, MEDIUM, pre-move created a needless desktop in a retile: fixed (same as the correctness MEDIUM).
- fix-proposal, LOW, busy script lock swallowed by the move: fixed differently.
  The regrid returns it and is retried; a placement does not, since its retry would place its window again, and a retile run by hand does not retry at all.
- fix-consistency, MEDIUM, `RetiledWindow` doc: fixed.
- fix-consistency, MEDIUM, "left where it is" texts: fixed.
- fix-consistency, MEDIUM, a window still being placed lost its zone in the move's grids: fixed.
- fix-consistency, LOW, `Overflowed` doc on an early return: fixed.
- fix-consistency, LOW, when windows move (placement mode off, `Regrid` doc, retile help): fixed.
- fix-consistency, LOW, watch descriptions: fixed differently.
  The watch's docs and file headers now say it; the `watch-window` short line and the `place-window` header name what the watch is for and are left.
- fix-affected-set, MEDIUM, "left where it is" texts: fixed (same as the consistency MEDIUM).
- fix-affected-set, LOW, a placement with mode off moves nothing: fixed in the package doc and the summary.

## Disputed

## Deferred

## Rulings
