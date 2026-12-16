# Let a piecer pause, hold and revive the run it was started for

`piecer-hold-own-run` · Task · bug, tender, dobby · running · Code-Burler-Review

## Seen

Three piecers tried to hold a stalled run and were refused:
two on `heddle-shared-operator-layer` (2026-12-10) and one on `area-trial-lyt` (2026-12-15).
Each then handed its stop to the orch.

The settlement table's `piecer-hold` row gives a piecer the verb at `full`, and its prompt names `lym tender pause <run> --hold`.
`refuseOutsideOwnReach` in `internal/tendercli/cli.go` lets an agent pause only its own pair, and a piecer has none.
The same check refuses `lym tender revive`, which the piecer's `respawn` verb names.

Report: `docs/research/stall-watch-holes.md`, cause 5.

## What to build

- A piecer may pause, hold, resume and revive the one run it was started for, and no other.
- The tender check reads the run from the piecer's own records, never from the caller's word.
- Every other caller keeps the reach it has today.
