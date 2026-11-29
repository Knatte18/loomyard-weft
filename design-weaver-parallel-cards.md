# Weaver runs independent one-card batches in parallel, each in its own worktree

`weaver-parallel-cards` · Note · enhancement, weaver

## Seen

With one card per batch, many cards of a plan touch disjoint files and could run at once (operator, 2026-11-28).
Weaver and Webster run cards one at a time in one working tree: git's index is one file per worktree, so two committing sessions race on its lock, and a session would see another's uncommitted edits (`internal/websterengine/doc.go`, "Why cards run one at a time").

## Idea

Weaver runs independent cards in parallel, each in a worktree of its own, and merges each card's commit back in plan order.
It needs:

- a plan that says which cards are independent, which today's plans do not carry;
- a worktree per parallel card, and a merge of the cards' commits back onto the task branch;
- a cap on parallel cards, since each card runs its own gate and parallel gates raise CPU load.

A plan that ends in cards depending on all earlier ones gains little.
The bench `docs/research/weaver-bench-revised.md` ran its cards one at a time and did not measure how many could run at once, so whether this is worth building is still open.
