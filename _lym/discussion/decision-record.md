## Goal

```markdown
Issue #440 asked that the batcher never place a card in a batch ahead of the cards it depends on, either by inferring the dependency or by a plan check that rejects undeclared ones. Task dag-batcher-run-stops infers what a card's refs signal, including an edge around refs the plan's language cannot parse. A dependency no ref expresses, such as one card relying on another card's measured figures, still gets no edge. Closing that needs a declared-dependency field in the plan format, a plan check that rejects a card whose undeclared dependency it can detect, and the dag batcher honouring declared edges. The plan format has no such field today, so this is a format change for its own task.

The arbiter of run dag-batcher-run-stops left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. The dag batcher orders cards by the dependencies their refs signal, including the new edge around a card that names an unparsed glyph ref. A dependency no ref expresses stays invisible to the batcher, as the landing summary states. This run adds no plan check for undeclared dependencies.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-door-two-way-for-plan-format-change (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
