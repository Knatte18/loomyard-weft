# No test shows describeEntry swapping in the undo clean gate on a dirty worktree

`describe-undo-gate-test` · Task · enhancement, shed, loom · running · Code-Burler-Review

Follow-up the arbiter of `finalize-uncommitted-leftover` left open when it accepted that run's fix (`ecab34bae`).

## Seen

The Describe row's clean gate holds the lead until it puts a stray edit back and names the defect in the description.
`TestUndoCleanGate` tests the gate alone and the recipes' gate names,
but no test in `internal/shedrecipe` shows that `describeEntry` swaps in the undo clean gate on a dirty worktree.

## Work

Add one tier-1 test in `internal/shedrecipe` that runs `describeEntry` on a dirty worktree and checks it uses the undo clean gate.
