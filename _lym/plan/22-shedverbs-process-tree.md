# Card 22 — shedverbs-process-tree

**Create:**
- `plan:internal/shedverbs#TestLoopIntegration_ProcessTree` -> `func TestLoopIntegration_ProcessTree(t *testing.T)`

**Edit:**
- `internal/shedverbs#runHelperRole`

**Delete:**
- `internal/shedverbs#TestLoopIntegration_ChildTreeDiesWithLoop`
- `internal/shedverbs#TestLoopIntegration_PanicKillsTheInFlightStepTree`
- `internal/shedverbs#TestLoopIntegration_ASignalledChildStaysRecordedInFlight`
- `internal/shedverbs#TestLoopIntegration_KeeperWaitsThroughATerminatingSignal`
- `internal/shedverbs#TestLoopIntegration_ProcessExitsAreMarked`

**Uses:**
- `internal/shedverbs#killWaiterOfStuckLoop`
- `internal/shedverbs#assertDeadLoopOfSignal`
- `internal/shedverbs#openLoopLog`
- `internal/shedverbs#groupChild`

**After:**
- `19-shedverbs-waiter-rules`

**Intent:** Fold the loop's process-tree tests into one `tier1` table (D4, D5), in `internal/shedverbs/loop_unix_integration_test.go` under its `!windows` constraint.

`TestLoopIntegration_ProcessTree` opens with `tiergate.Require(t, 1)` and holds the five cases D5 keeps as rows, each with every assertion of the test it replaces:
a child tree dies with its loop; a panic kills the in-flight step tree; a signalled child stays recorded in flight; the keeper waits through a terminating signal; the process exits are marked in the loop log.
A row that needs process-global state, as the five tests did, keeps it; the rows run in sequence where the tests ran apart.
The helpers the five tests shared serve the rows unchanged.
Its processes are those the five tests started, so the package's `tier1` process count does not rise.

`runHelperRole`'s doc comment names `TestLoopIntegration_ChildTreeDiesWithLoop`; it is updated to name the table's row (D8).
`TestLoopIntegration_ArmingRefusalStopsAsBootstrap` stays as the one flow over a built `lym` and a real hub.

**ImpactSummary:** Five `tier1` tests of one file become rows of one table; one helper's doc comment follows; no production code changes.
