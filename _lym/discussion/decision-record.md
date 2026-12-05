## Goal

```markdown
## Seen (gate-target-list-read-cost, Darn-Write)

Issue #394's own symptom: the implementer is told to read every file the card's target list and `Uses:` list name before it edits, so a card with a long target list costs a large read before any work.
Weaver, the hub's implementer, carries the rule in `contracts/stencils/weaver/weaver-template-batch.md`; Webster's `webster-body-implementer.md` holds the same rule.
`gate-target-list-read-cost` shortens the gate's own target-list lines only, and leaves this read rule as it is.

## Idea

Bound what the implementer reads for a long target list, such as the files the card changes in full and the rest on demand, or a card size limit at Plan.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - fslink-allowlist-out-of-scope-conflicts-main (class scope, severity MEDIUM, open in rounds 1)
  - uses-read-contradicts-one-read-round (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
