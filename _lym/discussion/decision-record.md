## Goal

```markdown
Rerun step 3 of the tenter trial now that 42084e2a7 stops counting writes into tenter's private home as host writes.
The last run's report is `docs/research/trial-step3-rerun-cs-sbone.md`.

## Steps

1. Check that the deployed lym holds 42084e2a7.
2. Turn `shuttle.tenting` on in `cs`, `sbone` and `lyt` with `lym config shuttle --layer default --set tenting=true`, run from each hub's prime; the hubs are sandbox hubs of this one.
3. Run step 3 on each hub as the earlier report did: one task per hub, one run each, no repeats.
4. If a tented start is refused again, stop that hub's run, turn `tenting` off on that hub again, and record the refusal text.

## Report

Add the results to a new report under `docs/research/`, naming each hub's outcome, the refusal text where one came, and the load during each call.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - load-during-calls-not-given (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
