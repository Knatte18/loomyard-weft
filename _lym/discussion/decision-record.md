## Goal

```markdown
The five-minute bound on how long a replaced lym binary holds every pass (reexecHoldBound in internal/dobbyengine/reexechold.go) rests on estimates from one morning's landing times, since the dobby's log had no line for a hold's start. The bound now logs a line when each hold starts and one naming how long it stood when it ends. Once it has landed, measure the holds over a day of landings from those lines, and retune reexecHoldBound if the figures call for a different value. The ruling on the run's F2 accepted the morning's estimate and leaves this measurement outside the run.

The arbiter of run dobby-reexec-hold-bound left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap: the one-morning estimate stands as the measurement, since it shows holds of about 5 to 10 minutes that stop every run's next pass, which meets the Idea's condition that the hold costs runs real time. Keep reexecHoldBound at five minutes. The fixer adds one sentence to the summary's '## Why five minutes' section saying the figures cover one morning of 2026-12-19, not a day of landings.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Measure from the dobby log as it stands

Decision: Proceed now: read the prime dobby's log at /home/knatte/Code/loomyard-LYMHUB/loomyard/.lym/beam/dobby.log, taking every hold-start and hold-end line since 0809ebc34 plus the re-exec lines of the days before it, paired with the landings on main over the same span, as the measurement. Retune reexecHoldBound only if those figures call for it; otherwise land the figures as the run's finding and keep five minutes.

Rationale: The operator forbids parking or waiting for a time span, and the log already holds more than the one morning the bound rests on: the earlier days' re-exec lines bound each hold just as the new lines do.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-figures-pool-pre-hold-reexecs (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
