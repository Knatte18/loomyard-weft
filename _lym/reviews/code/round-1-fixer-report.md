---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed skip of both the failed prune and the records removal behind it was not kept. A records root that fails to resolve once would then leave the local records branch behind with no error, while the base removeSibling still attempted the removal after a failed prune (aabc7b09d internal/fabricengine/remove.go:621-634). The rule now lists the records removal after a failed records prune, and that removal's outcome decides whether the removal goes on, so RemovalFailure needed no change."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed wording says every runner that removes a ref lives in destroy.go, but runTrackingDrop in internal/fabricengine/add.go drops a remote-tracking ref. The reworded doc.go claims only runners that remove a worktree, a branch or operator content, and lets a bookkeeping runner stay with its concern. The same claim in the runners.go header and the change description is narrowed to match."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1.** `fabriccore.Action` has an `Unrecorded` field. Add sets it on its lock-directory restore, `runLockDirRestore` records no entry for such an action, and reconcile leaves it unset. The known-difference line is gone from `_lym/landing/summary.md`.
- **F2.** New row `RemoveKeepsATaskBranchHoldingUnlandedWork` in `TestDestructionGate_RefusesOrActsPerCheck`. `Remove` does reach the task-branch delete in that state.
- **F3.** In `fabriccore.Removal` a failed records prune is followed by the records removal and a reread of the removed pair. `removalSibling` builds that action for both lists. New row `AFailedRecordsPruneStillRemovesTheSibling` in `TestRemoval`.
- **F4.** `AddFacts` has a `SkipPush` field, add's records branch resolve is `Local` under `SkipGit` or `SkipPush`, and `runWeftBranchResolve` consults origin only for a resolve that is not `Local`. No test was added.
- **F5.** `checkoutRead`, `takeOverRead` and `discardRead` replace the steps names. `discardRead` lost its `rec` and `sleep` fields, which `run` now takes as arguments. Every field of the other two is still read.
- **F6.** Reworded in `doc.go`, the `runners.go` header and the change description. A gate finding on two wrapped comment lines of the new `doc.go` text was repaired by rewriting them as one sentence per line.
- **F7.** The guard's reason names `removePendingRecord` and both its callers.
- **F8.** The case is the `AFailedPairDoesNotStopTheNext` row of `TestPruneEntries`, and the table checks the steps listed after a row's outcomes through `wantNext`.
- **F9.** `executor.go`'s header names the runner-map type.

`lym gate test --gate code-burler-fix` passed after the last change, and `lym loom validate-description` passed after the last edit of the description.

### Red checks

- `TestRemoval/AFailedRecordsPruneStillRemovesTheSibling` (tier0): with the new prune branch matching the code store instead, the walk ended after the first `read removed_pair` and `RemovalFailure` returned the prune.
- `TestPruneEntries/AFailedPairDoesNotStopTheNext` (tier0): with `groupOutcomes` stopping at a failed group, `Prune` listed nothing after the failed removal.
- `TestDestructionGate_RefusesOrActsPerCheck/RemoveKeepsATaskBranchHoldingUnlandedWork` (tier1): with `branchDirtinessOf` passing the branch itself as the landing ref of `DirtyUnlandedWork`, the branch was deleted and `CodeBranchKeptReason` was empty. A first break, mapping to `dirtyCheckedOutBranch()`, panicked on a nil location instead of allowing the delete, so it is not counted.

## Self-check

- fix-consistency, MEDIUM, the change description still called the destruction gate's broad test unchanged: fixed.
- fix-consistency, LOW, `doc.go` said a bookkeeping runner always stays with its concern, while `runMoveRecordRemove` is in `destroy.go`: fixed.
- fix-code-correctness, MEDIUM, the same sentence of the change description: fixed, merged with the first line.
- fix-proposal, LOW, F3 as first applied skipped the records removal after a transient prune failure and reported success: fixed, see F3.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
