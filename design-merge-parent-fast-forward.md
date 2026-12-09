# beam merge-parent: a beam only behind its parent gets a full darn task where a fast-forward would do

`merge-parent-fast-forward` · Task · enhancement, pawl, landing · running · Code-Burler-Review

Imported from [issue #426](https://github.com/Knatte18/loomyard/issues/426).

## Seen

`lym beam merge-parent hpc-models-comparison` filed `hpc-models-comparison-merge-in`, a full darn task:
Worktree-Create, Darn-Write, a Code-Review perch (`max_bounces: 1`, `hard_max_bounces: 4`), Describe and Finalize.
The beam held no commits of its own: its tip was an ancestor of `main`, and `main` was three commits ahead.
A fast-forward of the beam branch to `main` would have done the same, with nothing to merge, settle or review.
The operator's view: taking a simple change from the parent into a beam should not need a big task.

## Workaround

None; the darn task runs.

## Expected

`lym beam merge-parent` checks the beam against its parent first:

- When the beam's tip is an ancestor of the parent, it fast-forwards the beam branch, after the gate when the hub wants one, and files no task.
- When the merge has no conflicts, it lands the merge as a light run without the Code-Review perch,
  since the beam's own pull request reviews the merge again.
- Only a merge with conflicts files the darn task it files today.
