---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/flow.go#logPlaced
    summary: The placed line logs only the tile index among the target desktop's tiles and drops the report's Tiled flag, so a window KWin put in a tile of another desktop logs tile=-1 and reads as untiled.
    fix: "In internal/kwinplace/flow.go logPlaced, add a tiled value (false by default, placed.Tiled when the window is reported) and log it as \"tiled\" right after \"tile\". Add a sentence to logPlaced's doc comment saying tiled reports whether any tile of any desktop holds the window. In internal/kwinplace/flow_test.go TestFlow_PlaceCountsFromTheParentOrchWindow, put tiled=true after tile=0 in the wantLog of the NextStartsAfterTheOrchsDesktop and SameStartsOnTheOrchsDesktop rows, and tiled=false after tile=-1 in the AWindowKWinLeftUntiledLogsNoTile row. Unverified: that the captured log renders a bool as tiled=true; check the captured text if the rows fail."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/doc.go:76
    summary: "The new sentence on the post-move log sits before \"It then takes the placement lock\", so the paragraph reads as logging the move before taking the lock the move runs under, and the next \"It\" now points at a placement that moved its window."
    fix: "In internal/kwinplace/doc.go, move the line \"A placement that moved its window logs the desktop, output and tile KWin then reports it in, beside the planned ones.\" from its place after \"A window left where it opened therefore says why.\" to right after \"Under that lock it queries, plans, applies and records.\""
---

### [LOW] The placed line cannot tell an untiled window from one tiled elsewhere

**Location:** `internal/kwinplace/flow.go#logPlaced`

**Issue:** `apply.js` computes `zone` only over the target desktop's tiles (`apply.js:123-128`), while `tiled` covers every desktop's tiles on the tiling output (`apply.js:110-117,135`).
`logPlaced` logs `tile=placed.Zone` and leaves out `placed.Tiled` (`flow.go:371-375`).
When KWin carries the window to another desktop and into one of its tiles, the line says `desktop=B3 tile=-1`, which reads as untiled.
The Goal asks the line to name the tile the window stands in, as KWin reports it, and the report holds the flag that settles this case.

### [LOW] Package doc places the new log sentence before the lock it runs under

**Location:** `internal/kwinplace/doc.go:76`

**Issue:** The paragraph at `doc.go:72-79` walks a placement in order: it records the window, logs the plan, takes the placement lock, then queries, plans, applies and records under it.
The new sentence is inserted before "It then takes the placement lock", so the paragraph now describes the post-move log ahead of the lock and the apply that produce it, and the following "It" binds to "a placement that moved its window" rather than to every placement.

## Rejected

- Output may lag like Frame (lens:code-correctness F1): the Goal asks for the output "as KWin reports it", which is what `apply.js` reads; that KWin's `output` lags a move is unverified, and `TestContract_TheRealKWinAppliesAsRecorded` now pins it against a live session.

## Focus verdicts without a finding

the line is written after a successful apply and before the record, so a record failure keeps it;
an apply that errors has no report to read and returns its error;
desktop and output are read back in the same script run after being set, and the tile from `tiles[i].windows` after `manage`;
the `appliedReport` fake's new Zone, Tiled and Output reach no production reader but `logPlaced`, since `reportUpdateFrom` and `landedOn` read only Desktops and Frame;
the hoisted wantLog check keeps every assertion the unmoved rows held;
the moved rows' desktop and output would pass with planned values in place of reported ones, a single-case gap the rubric does not raise;
the apply recordings lack `output` because they were captured before it and need a live KWin to re-record, which the change description states.
