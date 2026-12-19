## Goal

```markdown
## Goal

`internal/farmlive` is the costliest package in tier 1 and the second in tier 2 by `lym gate report`'s `package_costs`,
and most of its time is `sleep_seconds`.
Replace each fixed sleep or poll interval in its tests with a wait on the event it stands for,
such as a channel, a listener's ready signal or an injected clock.

## Measure

State the package's `sleep_seconds` and CPU per tier before and after, from `lym gate report`'s latest rows.

## Limits

- Every test keeps what it proves against a real listener; nothing replaced by recorded behaviour.
- Add no test function.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - first-bind-wait-still-polls (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
