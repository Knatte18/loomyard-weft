## Goal

```markdown
Imported from [issue #473](https://github.com/Knatte18/loomyard/issues/473).

## Seen

With `shuttle.tenting` on, lym `ec61c79ff`, a darn run's writer failed to start three times in a row at Darn-Write:

`shuttle: check the tenter start: tenting: start <go bin>/lym for a check from <worktree>: signal: killed; way forward: make the lym binary <go bin>/lym runnable`

The run's trace logs give the length of each check of the same worktree:

| Start | Length | Result |
| --- | --- | --- |
| Darn-Write, 10:42:49 | 30 s | killed |
| tackler, 10:43:24 | 30 s | killed |
| Darn-Write, 10:44:26 | 32 s | killed |
| tackler, 10:44:59 | 27 s | passed |
| arbiter, 10:46:27 | 17 s | passed |
| Darn-Write, 10:47:42 | 30 s | killed |

The limit is `checkTimeout`, 30 s, in `internal/tenting/tenting.go`, whose `runCheck` kills the probe at the deadline.
That the deadline is what killed it is inferred from these lengths; no log line says so.
The machine was busy with test runs of another hub: a load average of 36 at the second failure, and between 10 and 20 at the last.

## Two faults

1. The limit sits too close to the probe's normal length on a busy machine, so starts fail at random.
2. The error never says the check timed out, and its way forward, to make the binary runnable, is wrong: the binary runs.

## Expected

- The check has room for a busy machine, or a timed-out check is retried as a transient failure and does not count as a repeated stop.
- A check ended by its deadline says so, with the limit and the time used.

## Workaround

Resume the run when the machine is less busy. One such resume has failed so far.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - hostgit-timeout-no-way-forward (class design, severity MEDIUM, open in rounds 1)
  - redfirst-checkout-timeout-read-as-missing-grant (class design, severity MEDIUM, open in rounds 1)
  - socket-check-timeout-wrong-way-forward (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
