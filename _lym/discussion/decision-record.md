## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-14): The plain arm's bench pairs, brief and gate calls

Decision: (a) The writer creates the two bench pairs harness-cost-bench-plain-kwinplace and harness-cost-bench-plain-pusher with lym fabric add from its own worktree, resets each with git reset --hard to its input's parent commit (0cfa0a248, fca3d21eb), lets fabric's pusher push them as usual, and once the report's figures are taken removes each with lym fabric remove --force --remote <slug>. (b) The subagent's brief is the input's board body plus the writer's standing lines: the skills list, no cd and no gate calls. (c) At most six lym gate test ./internal/<pkg> calls in all, one per package a plain arm changed, run with env -C <bench worktree>, in the foreground, one at a time, no --tier, no repeats.

Rationale: Bench worktrees by lym fabric add are the hub's route for benches, and their branches are lym's own and removed after. The standing lines match how a plain Claude session runs on this machine, with skills loaded, and no-gate is the body's no-gate-before-done. Six calls covers each package the two inputs touched.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
