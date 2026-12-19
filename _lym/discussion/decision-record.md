## Goal

```markdown
Both parts need one thing: a record of an llm driver's strand state that battenshed reads from a file, without a process, telling a live driver strand from a dead one, such as a heartbeat the driver writes.
The strand reading today is the DriverStrand seam wired in battencli, through the multiplexer.

## Skip idle probe passes

The dobby skips probe passes for an llm-driven running child only while a step holds the child's run lock.
Between steps, a live llm driver still gets a three-process pass on every probe interval,
because the only way to read strand liveness today goes through the multiplexer.
With the record, the dobby skips those passes too.

The arbiter of run dobby-pass-wave-followup-5af1cb left this outside the run when it ruled finding F2 of round 1 at Code-Bouncer.

## Late strand after a `none` revived marker

HaltQuiet treats a `none` revived marker as a spent revive.
When a driver strand appears later in the same halt and then dies,
its once-per-episode revive waits for a status write or a due binary re-step, which never comes for a hand-back halt.
The fix: HaltQuiet treats `none` as spent only while the child's recorded driver-strand state still shows no strand, read from the record above.

The arbiter of run dobby-pass-wave-followup-5af1cb left this outside the run when it ruled finding F4 of round 1 at Code-Bouncer.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 1)
  - driver-beat-tracks-waiter-not-strand (class decision, severity BLOCKING, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a0c69b -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run dobby-pass-wave-followup-0ae4d0: Option (a): the --until-stop waiter's beat stands as the board entry's record of a live llm driver. It skips passes for a running child while a waiter runs and for DriverBeatStale after it, and lets HaltQuiet revive a late strand once that strand has run a waiter. Two gaps are accepted: a driver handling a yield or error stop with state running, and a strand that dies before its first waiter.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-a0c69b (Driver liveness record for the whole life of an llm driver session).
<!-- /lym:ruling arbiter-r1-a0c69b -->
