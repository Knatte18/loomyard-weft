# Merge the parent once before halting on cost baselines a branch lacks

A loom run's verify gate halted on a budget-only result even when the result itself said the branch lacked the landings that set the cost baselines it was judged against.
Its findings named the remedy, a merge of the parent branch, and then stopped the run for someone to carry it out.
A branch forked before those landings can still run the costlier tests they replaced, so the finding need not be the change's own growth.

The verify gate (`loomshed.NewVerifyGate`) now takes a told parent merge (`loomshed.ParentMerge`).
When a verify command ends budget-only and its budget line names packages behind their baselines (`verifytree.Result.BudgetBaselinesBehind`), the gate merges the parent branch once and arrives again at once on the merged tree.
That second arrival runs the lints and the verify command afresh and never merges again.

- A pass after the merge passes the gate.
- Any other failure after the merge goes on as that failure would, its findings opening with the parent tip merged.
  A budget-only one still halts.
- A refused merge, or one that leaves HEAD's tree as it was, halts as before, its findings opening with why the merge did not help.

The merge is the new `landingshed.MergeParentIntoWork`: the parent merge step for a task branch holding work of its own.
It shares its tail with `MergeParent` (status commit, upstream tip after a fetch, parked merge-in clear, dirty-tree refusal, conflict-resolution session, merge record), and leaves out `MergeParent`'s refusal of a task head that is not an ancestor of the tip.
The gate entry in `shedrecipe` wires it over the run's landing deps, with the row's name as the producer.
A paused parent lock wait reads as a refused merge, so the run halts.
A run that records no parent branch merges nothing.
The guard pass of a fixer element takes no merge.

Closes #514

## Design decisions

- The gate still never judges against the merge base's baselines and never merges on its own without being told a merge; only the loom verify gate's wiring tells it one.
- The implementer's own verify sites, mid-batch, are left as they were: a parent merge landing between a batch's commits and its checks changes what those checks read.
- At most one merge per arrival, and no second run when the merge left the tree as it was, so a finding the parent's own baselines confirm halts after one extra command run at most.

## To check by hand

The merge inside a live run, with its conflict-resolution session, ran in no test here; the test drives the gate with a merge that runs `git merge` in a scratch repository.

## Merge danger

**Door:** two-way
**Blast radius:** loom
