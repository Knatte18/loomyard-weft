# The hold a piecer is given is always refused

`piecer-hold-always-refused` · Note · bug, dobby, tender

Depends on: [`stall-watch-holes`](design-stall-watch-holes.md)

## Seen

Three piecers tried to hold a stalled run and were refused:
two on `heddle-shared-operator-layer` (2026-12-10) and one on `area-trial-lyt` (2026-12-15).
Each then handed its stop to the orch.

## Cause

The settlement table's `piecer-hold` row gives a piecer the verb at `full`, and its prompt names `lym tender pause <run> --hold`.
`refuseOutsideOwnReach` in `internal/tendercli/cli.go` lets an agent pause only its own pair, and a piecer has none.
The same check refuses `lym tender revive`, which the piecer's `respawn` verb names.

## Idea

Let a piecer pause and revive the one run it was started for, or take both commands out of its prompt and the table.

Report: `docs/research/stall-watch-holes.md`, cause 5.
