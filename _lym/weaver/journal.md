## Batch 01-autonomy-route-row, attempt 1

The comment linter rejects a doc comment line over its length limit, so keep an `Action` constant's doc comment short.

Reads:
- `internal/stopclass/actions.go` lines 100-170: Action constants, actionRow, and actionOrder.
- `internal/stopclass/actions.go` lines 325-350: The tail of actionTable, where a new row goes.
- `internal/stopclass/stopclass_test.go` lines 150-200: TestDecide_ActionRows rows and its assertion loop.
- `docs/overview.md` lines 2318-2326: The end of the rendered autonomy table between its markers.

## Batch 02-autonomy-tick-record, attempt 1

The comment linter (`lym loom lint-comments`) rejects comment lines over its length limit and sentences wrapped mid-clause; the gate's cold fixer reflowed them, so write one sentence per line.
Card 5's `RunPostReceiver` takes any worktree location and resolves the prime itself through `orchroute.Prime`; card 6 can pass the caller's own location.
Tier0 and tier1 tests in `internal/dobbyengine` and `internal/orchroute` call `tiergate.Require` first.
`internal/autonomyengine` has its own `testmain_test.go` running under `tmuxkit.Main`.

Reads:
- `internal/orchroute/walk.go` lines 112-175: Destination, From, FromPair and Asker, the walk whose receiver RunPostReceiver reroutes.
- `internal/orchroute/asker_integration_test.go`: TestAsker's hubforge setup with a beam and pairs, the model for the tier1 test of RunPostReceiver.
- `internal/hubgeom/autonomy.go` lines 49-110: AutonomyQuietly and the level lookup, which reads unread (the row's unread column) on a failed read.
- `internal/dobbyengine/knockoff.go` lines 650-700: chaseLine, the chase line renderer whose question case now uses questionChaseOpeningFormat.
