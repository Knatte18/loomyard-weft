## Goal

```markdown
`internal/gatecli`'s tests cost about 4 100 git calls, 4 200 processes and 23 s of sleep at tier 2,
by `lym gate report`'s `package_costs` on 2026-12-17.
Part of that is the package's farm tests, which move out with the lymnet farm layer.

Once that move lands, read the package's counts again,
and cut the tests that repeat coverage by merging, dropping or moving them to a later tier, as PATTERN-test-speed asks.
The sleep goes first: a test that waits on a timer waits on the event instead.

State the aim and the result in git calls, processes and sleep seconds, never in wall seconds.
No test is replaced by a recording, snapshot or replay of git, a hub or a repository (PATTERN-test-stand-ins).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dotnet-build-only-step-dropped (class scope, severity MEDIUM, open in rounds 1)
  - file-waits-left-on-eventually-sleep (class scope, severity MEDIUM, open in rounds 1)
  - sleep-figure-uncounted-waits (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
