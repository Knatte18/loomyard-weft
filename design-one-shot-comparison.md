# Study: one-shot agent against LoomYard on three landed tasks

`one-shot-comparison` · Task · research, docs · starting · Worktree-Create

## Why

Many Claude users work one-shot: one agent, one prompt, no review, no iteration and no mechanical gates, and they say it works well.
LoomYard has no figure on what its recipes give over that.
This study measures it on tasks LoomYard has already landed, under controlled conditions.

## Study

Pick three code tasks landed on this hub from 2026-11-20 on, by their landing diff's changed lines:
one under 200, one from 200 to 800, and one over 800.
Leave out docs-only tasks, renames and research tasks.
The report names each task and why it was picked.

For each task:

1. Check out the landing's parent commit in a plain git worktree the study creates with `git worktree add` under `.scratch/`, and removes when done.
2. One-shot: one Claude subagent, model `claude-opus-5-5` at its default effort, gets the task's board body as it stood at release,
   the way a user would write the prompt, and works in that worktree once, with no follow-up prompt.
   It may write and run its own tests.
   No review, no second pass, no fix of its output by the study.
3. Measure the one-shot result and the landed result the same way:
   - the landed run's own added and changed tests, applied to the one-shot result as hidden tests: how many pass;
   - the hub's tests at tier 2 and below on the packages each diff touches: pass or fail per package;
   - one blind review: a fresh subagent, model `claude-opus-5-5`, effort high, reads the task body and both diffs,
     labelled X and Y in an order the study draws at random and records, and lists the defects of each by severity
     without knowing which came from where;
   - the changed lines, wall time and token spend of each, with LoomYard's spend read from the run's records.

Report each task's figures side by side in `docs/research/` with a line in its index,
and say where one-shot was as good, and where it was worse and by how much.
State the limits: three tasks, one one-shot attempt each, and one reviewer.

## Cap

Three tasks; one one-shot attempt per task; one blind review per task.
That is three one-shot subagents and three review subagents in all, and no more.
No `lym` run, pair or board entry is made for the one-shot attempts.
