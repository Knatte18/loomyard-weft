# Remove the uncalled Fabric.warpWorktreeDirty

`Fabric.warpWorktreeDirty` in `internal/fabricengine/pull.go` lost its last caller when pull moved its warp dirtiness read onto the shared snapshot reader (`snapshotReader.dirty`).
The test that every production function is reachable from a `main` package (`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym`) fails on it.

This change deletes the method.
Pull's behavior is unchanged: its refusal of a pull over uncommitted tracked warp changes already reads that state through the snapshot reader, with the same tracked-only scope.
The helpers the method wrapped, `worktreeDirty` and `scopeTracked`, keep their other callers in the package.

## Design decisions

- Removed the method rather than giving it a caller: the snapshot reader is the one path every verb reads its dirtiness through, so a second reader in pull would duplicate it.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
