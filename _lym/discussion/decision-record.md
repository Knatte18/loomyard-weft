## Goal

```markdown
When a loop's step ends in an error or an interruption, the loop records the failed stop with `shedengine.WriteFailedStop` (`internal/shedverbs/loop.go:302-314`).
When that write fails, for example on a status read or decode error, the loop only logs a Warn and goes on to build and print the error envelope.
The dead-loop path does the same (`internal/shedverbs/loopwait.go:678-687`, reached from `deadLoopStop` at `loopwait.go:639-650`), and `deliverEnvelope` then retires the pid record (`loopwait.go:542-548`).

The status file stays `running` with no driver behind it, and the only trace of the failure is the one envelope printed.
The next waiter sees a free lock, no pid file and no envelope, and starts a fresh loop on a run whose last step failed, with nothing on disk naming the failure.

Fix in one line: return the write's error in the envelope as a hard stop instead of logging it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - unrecorded-stop-trailing-way-forward-says-rerun (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
