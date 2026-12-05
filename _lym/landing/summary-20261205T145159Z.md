# Run the clean gate on every Describe row before its description gate

A Describe session could end its turn with an edit to a source file left uncommitted in the task worktree.
Finalize then refused the merge-in over that path, and no later row of the run may commit or drop a source edit,
so the run stayed halted until someone outside it cleaned the tree by hand.
In the case that showed it, the Describe session corrected one line of a package doc comment while it wrote the description, and left the edit uncommitted.

## What changes

- The Describe row of the darn, jacquard, sampler and hardener recipes runs the `clean` gate before its `description` gate.
  The tapestry recipe gets it through its jacquard block.
  A Describe session that leaves an uncommitted or untracked path in the worktree is held at its turn end and re-prompted with the paths, as the writer and the code-review fixer already are.
- The Describe prompt (`contracts/stencils/landing/landing-template-describe.md`) says the session changes no file but the description, and names a code defect it notices in the description instead.
  When its turn end is held over worktree paths, it puts each changed file back as the task branch holds it and deletes each file it created.
- `internal/landingshed`'s package doc states the Describe table's gate order.

## Design decisions

- The edit is undone at the row that made it, not committed by Finalize.
  The Describe session runs after code review, so a source edit it commits would land unreviewed;
  the Describe prompt already forbids it to commit or change anything but the description.
- A Describe session that still leaves the tree dirty once its three clean-gate attempts are spent halts the run at Describe, before PR-Review and Finalize.
  A resumed run re-spawns the session under the same gate.

## Tests

- `TestRecipe_DescribeRunsTheCleanGateFirst` (`internal/loomrecipe/recipe_test.go`) parses every embedded recipe and checks that each Describe row's gates are `clean`, then `description`.
  It fails on the code before this change, where the rows carry the description gate alone.
- `TestDarnVerifyBudget`'s expected gate attempts for the darn and sampler Describe rows now include the clean gate.

## Merge danger

**Door:** two-way
**Blast radius:** landing
