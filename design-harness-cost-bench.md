# Compare a darn light run with one plain Claude session on the same two tasks

`harness-cost-bench` · Task · research, loom, report · starting · Worktree-Create

## Question

How much does a darn run with profile `light` cost per landed change, against one plain Claude session doing the same task with no review,
and what does darn's review catch that the plain session leaves in?
`lym report cost --since 2026-12-13` puts the writer at about 19% of a run's spend, review and fixes at about 27%.

## Inputs

Two tasks that already landed as darn with profile `light` since 2026-12-13, chosen by the writer:
each between 100 and 600 changed lines, each in a different package, both with at least one Code-Review finding taken.
Their landed runs are the darn arm; their cost comes from their usage records and is not run again.

## Plain arm

For each input, the writer:

1. Creates a bench worktree from the task's worktree with `lym fabric add`, reset to the input's parent commit on `main`.
2. Starts one subagent through the Agent tool, model `opus`, effort `medium`, with the input's board body as its only brief,
   working in the bench worktree, with no review, no plan and no gate before it says done.
3. Records the subagent's token use and dollar cost from its session record.
4. Runs `lym gate test ./internal/<pkg>` for each package the plain arm changed, naming each package, and compares its diff with the landed commit.

Cap: two inputs, one plain run each, one model and effort as above, no repeats.
The writer runs everything from its own pane; it lifts no standing rule.

## Report

A committed report under `docs/research/` with, for each input:
dollars and tokens of each arm, changed lines of each, the gate result of the plain arm,
and each Code-Review finding the darn run took, marked as present or absent in the plain arm's diff.
End with the cost per landed line of each arm and what darn's review bought for the difference.
