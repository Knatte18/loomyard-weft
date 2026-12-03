# Remove dobbyengine.LookupWindowPlacement, which no main reaches

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on `internal/dobbyengine.LookupWindowPlacement`:
only `tasksetting_test.go` called it.
The one production read of `beam.window_placement`, in `reedcli/placewindowchild.go`, goes through `dobbyengine.LookupWithSource`,
since it logs which place set the mode.

## What changes

- `LookupWindowPlacement` is removed from `internal/dobbyengine/tasksetting.go`.
- The tests that drove it read the key through `LookupWithSource` instead, with the same rows and expected values.
  `LookupWindowPlacement` was a bare call of `LookupWithSource` through `lookupTaskSetting`, so the tests pin the same behaviour.
- The package doc in `internal/dobbyengine/doc.go` drops it from the list of per-task lookups and names `LookupWithSource` as the reader of `beam.window_placement`.

## Design decisions

- The function is removed rather than given a production caller.
  Routing `placewindowchild.go` through it would lose the source that call site logs, so it would need `LookupWithSource` anyway.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
