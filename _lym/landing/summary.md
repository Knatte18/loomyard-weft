# Fold machinecli's hub-building tests into flows that build hubs once

`internal/machinecli` spent almost all of its test cost on two integration tests that built new git hubs per subtest.
This change makes each of them build its hubs once and run its cases in order over them.

- `TestName_SweepsHubs` built two hubs and a second clone for each of its three subtests.
  It now builds them once and runs the refused name collision, the rename, and the forget of the former name as one ordered flow.
  The refusal writes nothing, so the rename starts from the same state it started from before.
  The forget step had already run the rename before forgetting, so it now reuses the flow's rename instead of repeating it.
- `TestStart_HandsEachPlacedWindowToThePlacementChild` built a hub and a pair per row.
  Both rows now share one hub.
  The failed hand-off row runs first: it starts no placement child, so the hub's places file is still empty for the row that checks the placed entries.

Every assertion the old subtests made is kept.
A failed step ends its flow, since later steps depend on the state it leaves.
No production code changes.
The package's unit tests start no process and are unchanged.

## Cost

Processes and git calls of the package's whole test run, both measured on the same host:

| | Processes | Git calls | Top-level tests |
|---|---|---|---|
| Before (recorded cost of the base) | 870 | 870 | 15 |
| After (branch tip) | 445 | 445 | 15 |

The top-level test count is unchanged, because the fold only merged subtests within the two existing tests.

## Design decisions

- The before figure is the base's recorded cost on that host, not a rerun of the base commit.
  Process and git call counts do not depend on the host.
- Another change in flight adds a restore-bytes integration flow to this package.
  Once both land, the package's cost will be this change's figure plus that flow's cost.

## Merge danger

**Door:** two-way
**Blast radius:** tests
