## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - llm-driver-park-writes-no-hand-back (class scope, severity MEDIUM, open in rounds 1)
  - restart-mid-second-arbiter-attempt-reads-closed (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
