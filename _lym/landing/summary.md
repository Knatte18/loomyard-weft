# Cut the processes and git calls of the `internal/machinecli` tests

`internal/machinecli` is among the costliest Go test packages by the processes and git calls its tests start.
This folds the tests that built a hub per subtest so that each builds its fixture once.
Only test files change.

| `internal/machinecli` tests | Before | After |
| --- | --- | --- |
| Processes | 870 | 452 |
| Git calls | 870 | 452 |
| Top-level tests | 15 | 15 |

The process and git call figures were both measured on the host `septim`.

- `TestName_SweepsHubs` is now one ordered flow over one set of hubs:
  a refused name collision, then a rename, then a forget of the former name.
  Each step starts from what the step before left, and a failed step ends the flow.
  The forget step relies on the rename step's rename instead of making its own.
  The refused step pulls the first hub's board,
  so the rename step pushes `o-old` from the second clone after that pull.
  This keeps it a beam only origin holds when the rename runs.
- `TestStart_HandsEachPlacedWindowToThePlacementChild` shares one hub across its rows.
  The failed hand-off row now runs first, because it places nothing and so leaves the hub's places file empty
  for the next row.

## To check by hand

- The rename step in `internal/machinecli/sweep_integration_test.go` had lost its origin-only beam to the shared fixture.
  This is fixed, and the step failed with the rename's pulls removed; confirm that the fixed step covers the rule.

## Merge danger

**Door:** two-way
**Blast radius:** machinecli
