## Goal

```markdown
## Goal

Bring `internal/gatecli`'s tests under the 60 s package budget, as 617043b77 and 4bdfda73c did for `internal/fabricengine`:
find the tests that repeat a costly step, such as a hub build, a gate call or a tenter start,
share that step once per test binary or fold the repeating subtests into one broad test.

## Measure

Start from `lym gate report`'s slowest tests and `package_costs` for the package,
and state the before and after figures in the change description.

## Limits

- Every test keeps what it proves; nothing replaced by recorded behaviour.
- Fewer, broader tests; add no test function.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-figures-miss-after-package-costs (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
