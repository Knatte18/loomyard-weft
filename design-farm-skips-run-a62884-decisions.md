# Decide whether lym gate report should show how long the local run of farm-skipped tests takes

`farm-skips-run-a62884-decisions` · Note · feature

Depends on: [`farm-skips-run-b-followup-0332a0`](design-farm-skips-run-b-followup-0332a0.md)

The report `docs/research/farm-skips-run-b-followup-0332a0.md` found that the tests a farm skips now start beside the farm run, and that a landing gate starts 48 of them against 154 before. No fault was found.

One finding asks for a decision:

- `lym gate report` gives `skipped_rerun_start` but no end or duration of that local run, so how close it comes to outlasting the farm part can only be bounded from the start of the next tier. Decide whether to record and report its duration, or to leave it, since the second gate lost only about 1 s after the farm part.