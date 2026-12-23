# A run's second stop posts the first stop's question

`stop-question-stale` · Task · bug, shed, loom · draft

Depends on: [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md)

## What was seen

On 2026-12-23 the run `study-sandlock` in the tenter hub stopped twice at Finalize, for two different causes:

1. 19:36Z: the local `main` was ahead of its upstream.
   The run's post to its orch asked for `main` to be pushed, which was right.
2. 19:41Z: the finalize gate failed and the merge fixer escalated a decision, after `main` was pushed and the run resumed.
   The run's post, from the hub's `LOOM` sender, carried the new halt's id, `Finalize/20261223T194127.125460802Z-2`,
   and the new drive report, but repeated the first stop's question and options about pushing `main`.

Only the separate `[batten notice]` named the second cause.
An orch that acts on the question alone takes a step that is already done and resumes into the same stop.

The run's records hold one arbiter attempt and one tackler attempt, both under `attempt-1`,
so the likely cause is that the second post reused the first stop's hand-on.
That is not checked in the code.

## Expected

The question in a stop's post belongs to the halt the post names.
When no agent has written a question for that halt, the post gives the halt's own reason and its report,
here the options in `.lym/loom/Finalize-fixer-report.md`.
