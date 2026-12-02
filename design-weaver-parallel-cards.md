# Weaver runs independent batches in parallel, each in its own worktree

`weaver-parallel-cards` · Note · enhancement, weaver

## Seen

With one card per batch, many cards of a plan touch disjoint files and could run at once (operator, 2026-11-28).
Weaver and Webster run cards one at a time in one working tree: git's index is one file per worktree, so two committing sessions race on its lock, and a session would see another's uncommitted edits (`internal/websterengine/doc.go`, "Why cards run one at a time").

Since `3630becca` (`weaver-tuning`) Weaver no longer defaults to one card per batch:
its `dag` batchifier (`internal/batcher/dag.go`) puts up to 6 cards in a batch within a context budget.
Since `4eb1faff4` (`webster-dag-style-batching`) Webster's `wide` profile uses the `dag` batchifier too, so its batches may hold cards apart in the plan; `cautious` stays on the contiguous `cost` batchifier.
The batches still run one at a time.

## Operator decision (2026-12-01)

Too risky to take now: priority low, and left out of the bug wave's triage.

## Idea

Weaver runs independent batches in parallel, each in a worktree of its own, and merges their commits back in plan order.
It needs:

- the dependencies between batches: the `dag` batchifier already derives a dependency graph over a plan's cards from their refs
  (a card that deletes or renames depends on every earlier card), and nothing yet uses it to run batches side by side;
- a worktree per parallel batch, and a merge of their commits back onto the task branch;
- a cap on parallel batches, since each batch runs its own gate and parallel gates raise CPU load.

A plan that ends in cards depending on all earlier ones gains little.
The bench `docs/research/weaver-bench-revised.md` ran its cards one at a time and did not measure how many could run at once, so whether this is worth building is still open.
