# Measure whether arras still needs Parent-Align before Code-Review

`parent-align-worth` · Task · research, landing, loom · starting · Worktree-Create

## Seen

`arras` and `tapestry` merge the parent tip into the task and run the `landing` gate at Parent-Align (`internal/landingshed/parentalign.go`), before Drift-Verify and Code-Review.
Finalize merges the parent again and gates again before it lands.
`darn` has no Parent-Align row and lands fine.
The operator asks whether the row is still needed now that the farm makes gates fast (operator, 2026-12-15).

## Idea

From landed `arras` run records, read run nothing: for each Parent-Align, did its merge resolve a conflict, did its gate fail, and what did that save Code-Review and Finalize.
Price the row in hours and dollars.
Recommend keeping it, dropping it from `arras` as `darn` has, or keeping only its merge without the gate.