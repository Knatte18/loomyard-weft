# Remove dead Fabric.warpWorktreeDirty

`dead-warpworktreedirty` · Task · enhancement, fabric · starting · Worktree-Create

Depends on: [`fabric-runners-first`](design-fabric-runners-first.md)

## Seen (2026-12-02)

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` (upkeep gate) fails:

`internal/fabricengine/pull.go:171:18: internal/fabricengine.Fabric.warpWorktreeDirty is reached by no main package of the module`

`fabricengine: every verb reads its snapshot through the shared reader` (aabc7b09d) moved pull's dirty read onto `snapshotReader.dirty`, and no caller of the method remains.

## Idea

Remove `Fabric.warpWorktreeDirty` from `internal/fabricengine/pull.go`, or give it its first caller.
