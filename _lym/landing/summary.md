# Merge the parent before halting on cost baselines the branch lacks

A verify could fail only on test packages over their time budget or cost baseline,
with those baselines set by landings the branch does not have.
The run halted and left someone to merge the parent branch and resume it.
The run now merges the parent itself once, and verifies again when the merge changes HEAD's tree.
It still halts when the merge is refused or fails, or when the tree is unchanged.
A second verify that fails is handled as any verify failure of its kind, so ordinary test failures go to the fixing session.
The findings of a failure after the merge say what the merge did.

Closes #514

## Design decisions

- The merge applies only to a budget-only result with `BudgetBaselinesBehind` set.
  `verifytree.MergeForBaselines` holds the shared step, and each verify site that merges is told its merge through `verifytree.ParentMerge`.
  The baselines themselves are judged as before.
- The recipe's `verify` entry uses `landingshed.MergeParentIntoWork`, which settles conflicts through a conflict-resolution session.
- The Webster run verify and the Weaver plan-level verify use `landingshed.MergeParentCleanIntoWork`.
  Their commit checks accept only a conflict-free parent merge,
  so a conflict aborts the merge and halts (`mergeresolve.Deps.RefuseConflicts`).
- The merge takes the parent's upstream tip after a fetch.
- A landing setup that names no parent branch merges nothing.
- The Weaver batch verify and the PR-Review head check still halt with no merge.
- A paused parent lock wait halts with a reason saying the pause still stands,
  and names `lym loom pause --clear` as the step before resuming.

## To check

- The merge has not been run inside a live run.
  In particular, check that a conflict-resolution session started by the `verify` entry's merge can run
  while that row's own writer or fixer session is live (`internal/shedrecipe/entries_gate.go`, `internal/mergeresolve`).
- A halt after the merge can still advise merging the parent branch (`internal/verifytree/parentmerge.go`).
  This is meant for a local parent branch holding a landing its upstream lacks,
  since the merge takes the upstream tip; check that the advice reads right there.
- Check that the halt on a paused parent lock wait states the truth about the pause,
  and that its way forward works (`MergeParentIntoWork` and `mergeIntoWork` in `internal/landingshed/parentmerge.go`).

## Merge danger

**Door:** two-way
**Blast radius:** loom
