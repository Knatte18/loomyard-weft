---
round: 2
focus:
  - "Reproduction: the board entry's `## Idea` asks to reproduce the reported state from a recorded KWin snapshot. Check whether `internal/kwinplace/testdata/recordings` and its tests now hold and replay that state (desktop B3 with five lym windows, three tiled 1x3 and two loose, a run window on B4, places.json homing six worktrees on B3). Check too where any recording came from: captured on a machine or written by hand."
  - "Zones: the board entry asks that every lym window on a desktop sit in a zone and names `internal/kwinplace/apply.js` as a change site. Settle whether the diff meets this, why only some of the windows on the reported desktop were tiled, and whether the `## Not covered` section of `_lym/landing/summary.md` leaves out anything the entry asks for."
  - "Capacity: the board entry asks that no desktop hold more lym windows than its grid tiles. Check `Plan`, `Capacity` and `hubWindowsOn` in `internal/kwinplace`, including a window whose caption no longer contains its entry's title, and whether a test shows the outcome."
  - "Change description: check each claim in `_lym/landing/summary.md` on the cause, screen capacity, fixed captions and hand-moved windows against the code and the evidence the diff carries. A home is written in `internal/kwinplace/places.go` only for a placement that neither fell back nor overflowed."
  - "Tests and docs: check that `TestPlacementRequest` in `internal/reedcli/placewindowchild_integration_test.go` fails on a wrong parent title, a beam parent included; that `TestStandInAnchor` in `internal/kwinplace/planner_test.go` pins the one-desktop check for a titled window with no places entry; and that the `ReportUpdate.Fallback` doc in `internal/kwinplace/places.go` matches every stand-in anchor the code can use."
---

The entries cover the asks of the board entry and the places the next round's changes are likely to touch.
