## Goal

```markdown
`internal/shuttleengine/stop.go:32-34` `saveState` writes the waiting handle's in-memory `RunState` whole, and the handle never re-reads it. It is called by `markStarted` (`wait.go:1642`), `setOperatorHoldReminded`, `setAPIContinued` and `notifyHeld` (`hold.go:251`, `:416`, `:439`), `finalize` (`wait.go:2078`) and others. Other processes change the same record under its lock: `recordStop` (`stop.go:212-220`) sets `Outcome=stopped` and `Interrupted`, `markNoResume` (`crashresume.go:140-144`) sets `NoResume`, and the usage-limit writer appends `UsageLimitWaits`.

A `lym shuttle stop` from another process followed by a hold notice in the waiting process rewrites the record as running with `Interrupted` false, so the interrupted-resume path no longer sees the stop; the same write clears a set-aside `NoResume` and drops another process's usage-limit wait. `reconstruct` (`attach.go:316-319`) and `typePendingPrompt` (`run.go:1065-1078`) save a copy read earlier outside the lock in the same way.

Fix in one line: make each of these writes an `updateRunState` that changes only its own field.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - reprompt-relaunch-writes-strand-into-stopped-record (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
