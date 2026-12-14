# Log where a placed window stands after its move

A placement that moved its window logged only its plan (`kwinplace: planned the window's place`).
Nothing said where the window ended up afterwards,
so a log could not tell a successful placement from one where KWin left the window somewhere else.

## What changes

- `apply.js` reports each window's output name on its `window` lines, and `AppliedWindow` carries it as `Output`.
- After a successful apply, `Flow.placeLocked` logs one Info line, `kwinplace: placed the window`.
  It names the desktop, output and tile the apply's report shows the window in (`desktop`, `output`, `tile`).
  Beside them it names the planned values (`planned_desktop`, `planned_output`, `planned_tile`).
  Desktops are logged by name, as the plan line logs them.
  `tile` is the index among the target desktop's tiles, `-1` for none of them.
  A window on every desktop logs `desktop=all`, and one missing from the report logs `not reported`.
- The package doc states the new log line.

## Design decisions

- The landed values come from the apply's own report, read right after the move under the placement lock, so the line costs no extra query.
- Placements that move nothing (mode off, or no parent orch window found) already log why the window stays, so they get no new line.
- The line is written before the placement is recorded, so a failed record write still leaves it in the log.

## Tests

- `TestFlow_PlaceCountsFromTheParentOrchWindow` checks the new line on its moved rows.
  A new row has KWin's report leave the window untiled, and expects `tile=-1` beside `planned_tile=0`.
- The fake apply report in `flow_test.go` now carries each window's output and its tile.
- `TestContract_TheRealKWinAppliesAsRecorded` (needs a live KWin session, so it runs only on purpose) also checks that each moved window reports the tiling output.
  It was not run for this change.
  The recorded apply journals predate the `output` field; decoding them gives an empty output, and no test compares apply field names against them.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
