## Goal

````markdown
Imported from [issue #478](https://github.com/Knatte18/loomyard/issues/478).

## What happened

A run's weaver session read `idle-stalled` with cause `api-error` while its step loop still read `running`, and the loop's reading stood:

```
time=2026-12-16T13:34:09.429+01:00 level=WARN msg="shuttle: session state disagrees" loop=running state=idle-stalled cause=api-error stands=loop
```

The same halt lists `stopped shuttle runs: ly:peer-ssh-entry-link:weaver`.
The loop was still alive at 13:58:54+01:00, about 24 minutes later, when a SIGTERM ended it.

The study `docs/research/stall-watch-holes.md`, cause 1, found a second hole on the same path:
an API error in a session's first own turn is never read,
since `Claude.ParseEvents` drops the `StopFailure` hook line, so `ReadAgentActivity` reports no error.

## Why it is abnormal

A session stalled on an API error does no work, yet the only sign is one warning, after which the loop's `running` reading is kept.

## What to do

- `Claude.ParseEvents` reads the `StopFailure` hook line, so an API error in a session's first own turn reaches `ReadAgentActivity`.
- Bound how long `stands=loop` holds over an `idle-stalled`/`api-error` session:
  nudge or restart the session, or halt as `transient-stop`, when the session stays stalled.

Provenance: peer-ssh-entry-link/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 2)
  - usage-limit-read-before-transcript-lands (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-bb9e53 -->
- Ruled by arbiter on 2026-12-17, on finding F9, at round 1 at Code-Bouncer of run step-loop-idle-stalled-unbounded: Accept the gap. A usage-limit stall stays out of the API-error stall bound, since no re-send or end before the limit's reset mends it, and the run deadline still bounds it. Keep the code as it is.
  Follow-up work outside the run, filed as the board note step-loop-idle-s-followup-bb9e53 (Resume a StopFailure usage-limit stall at the limit's reset).
<!-- /lym:ruling arbiter-r1-bb9e53 -->

<!-- lym:ruling arbiter-r2-3e4aa5 -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 2 at Code-Bouncer of run step-loop-idle-stalled-unbounded: Accept the gap, as the round 1 ruling on F9 did. A usage-limit stall stays out of the API-error stall bound, since no re-send or end before the limit's reset mends it, and the run deadline still bounds it. Keep the code as it is. The reset-resume work is already filed as board note step-loop-idle-s-followup-bb9e53.
<!-- /lym:ruling arbiter-r2-3e4aa5 -->
