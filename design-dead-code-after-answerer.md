# Remove the six functions no main reaches since autonomy-answerer

`dead-code-after-answerer` · Task · enhancement, orch, drift, loom · starting · Worktree-Create

## What was seen (2026-12-07)

The board tidy's upkeep gate after the `autonomy-answerer` landing (382252259) failed one guard test in tier1:
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (cmd/lym).
That landing removed `stopclass.RenderActionsAt` and the orch autonomy role files,
which left six production functions that no main reaches:

- `stopclass.rowNames.name`, `rowNames.text` and `rowNames.cell` (internal/stopclass/actions.go)
- `driftengine.JudgeAskParentKeyName` (internal/driftengine/config.go)
- `loomengine.DiscussionInteractiveKeyName` and `loomengine.RaddleAutoApproveKeyName` (internal/loomengine/keys.go)

## Work

- For each, remove it when nothing but tests uses it, together with the tests that only cover it;
  where a main should reach it, wire it back instead.
- The guard test above passes.
