## Goal

```markdown
## What was seen

The `ts-gatecli` run moved only the farm decisions of `internal/gatecli` into I/O-free code (`internal/farmcore`).
Its review left two findings open, accepted at the review's budget:

- The non-farm integration files `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go`
  still drive their decisions through live hubs, so the package misses its targets of 20 s at tier1 and 30 s at tier2.
- `TestFarmListenAuthenticatesTheFarm` no longer drives the two corrupt-token listen refusals, a truncated token and a non-hex one,
  so no test reaches `runFarmListen`'s classification into `farmcore.TokenInvalid` and its refusal.

## Work

- Move the decisions those three files drive through live hubs into code that does no I/O, test them as tier0 rows,
  and keep a few broad tests over a shared rig for what only a live rig shows.
- Put back the corrupt-token loop in `TestFarmListenAuthenticatesTheFarm`: for `"11"` and a 64-character non-hex token,
  write it to the token path and assert the "holds no farm token" refusal.
- Measure on the final commit with `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`,
  two runs per tier, against the base.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - live-checks-dropped-no-covering-test (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
