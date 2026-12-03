# fabricengine: remove the uncalled Fabric.warpWorktreeDirty

Removes the unexported method `Fabric.warpWorktreeDirty` from `internal/fabricengine/pull.go`.
Pull reads the warp's tracked dirtiness through `snapshotReader.dirty`, which left the method without a caller,
and `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` reported it
as reached by no main package.
Behavior does not change.

## To check

- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` has no recorded run on this change.
  Run it to confirm that it passes.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
