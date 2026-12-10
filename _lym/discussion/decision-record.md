## Goal

```markdown
## Seen (2026-12-10)

The darn writer of `ts-gatecli-task-gate` asked its parent a question (#7030), ended its turn and was held.
The autonomy module started an answerer for the question.
Loom's shuttle notice "ended a turn without its output files and is held" still went to the autonomy module,
which forwarded it to the orch as a `run-post` with verdict `orch` (#7032, 08:57:21).
The answerer posted its reply three seconds later (#7033, 08:57:24).
The orch got a stop to settle that the answerer was already settling.

## Idea

While an answerer is working on a run agent's marked question,
the autonomy module holds back loom's "held, waiting on its question" notice for that agent.
It forwards the notice only if the answerer times out or fails and the question goes to the orch.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-omits-answerer-notice-hold (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
