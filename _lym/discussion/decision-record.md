## Goal

```markdown
## Aim

Part of project test-speed: cut tier1 time where tests wait out real push backoff delays (operator, 2026-11-28: prioritise everything that lowers gate CPU and time).

## Seen

`docs/research/speed/test-time-measure-2026-11-27/report.md`, section Packages worth a cut:

- `internal/boardengine`: `TestSetOwners/Refusal_TransportFailureAtPush` (7.8 s) and `TestBoard_SetStatusPushed/UnreachablePushKeepsTheCommitLocal` (7.2 s) run about as long as the 1 s, 2 s and 4 s delays of `gitrepo.PushBackoffDelays`. Neither top-level test is parallel, so the two add up to most of the package's time.
- `internal/pairteardown`: `TestHandOverOwnedElsewhere/AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` (7.3 s) has the same shape; it and `TestPushRun_HandsOverOnATakeover` do not run in parallel because its rows install the process-wide push notifier.

The report says the backoff match comes from durations and code reading: time the sleep first.

## Change

- Confirm each slow row waits out the push backoff.
- Let these tests pass a stub sleep, or zero delays, down to the push, through the existing seams, so no row waits in real time.
- Where the process-wide push notifier bars `t.Parallel`, pass it in instead if that is a small change; otherwise leave it and say why.
- Report the package tier1 test time before and after, once each.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - failed-push-notice-via-runpush-notifier-untested (class design, severity MEDIUM, open in rounds 1)
  - handover-doc-overstates-backoffsleep-reach (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
