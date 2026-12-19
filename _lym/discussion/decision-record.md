## Goal

```markdown
## Seen

With passes in the dobby's process, the binary check re-execs onto a changed lym binary only once no pass is in flight, and no pass starts until then.
A deploy follows every landing, so each landing holds every run's next pass until the longest pass in flight ends.

## Idea

Measure how long the hold stands after a deploy, from the dobby's log, over a day of landings.
If it costs runs real time, let passes start again once the hold has stood past a set time, and re-exec at the next moment with no pass in flight.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - reexec-hold-bound-restarts-on-false-reading (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-de2c62 -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run dobby-reexec-hold-bound: Choice (b): keep the per-deploy bound in the diff, since the Idea measures and bounds the hold that stands after a deploy, and a further deploy is a new deploy with its own hold. The fixer changes no hold logic. It rewords doc.go:50, the reexecHoldBound and holdsPassesForReexec doc comments and the summary's 'The hold now lasts five minutes at most' so they say each hold lasts the bound at most, and a further deploy or a failed stat during a hold ends it and starts a fresh bound. It adds a row to the new passes_test.go hold subtest where BinaryReplaced reads false for one tick at minute four and true again, asserting that passes run on that tick and a fresh five-minute hold starts after it. The proof is lym gate test ./internal/dobbyengine.
<!-- /lym:ruling arbiter-r1-de2c62 -->

<!-- lym:ruling arbiter-r1-ef7bb3 -->
- Ruled by arbiter on 2026-12-19, on finding F2, at round 1 at Code-Bouncer of run dobby-reexec-hold-bound: Accept the gap: the one-morning estimate stands as the measurement, since it shows holds of about 5 to 10 minutes that stop every run's next pass, which meets the Idea's condition that the hold costs runs real time. Keep reexecHoldBound at five minutes. The fixer adds one sentence to the summary's '## Why five minutes' section saying the figures cover one morning of 2026-12-19, not a day of landings.
  Follow-up work outside the run, filed as the board note dobby-reexec-hol-followup-ef7bb3 (Measure the re-exec hold over a day and retune its bound).
<!-- /lym:ruling arbiter-r1-ef7bb3 -->
