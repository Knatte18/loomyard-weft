## Goal

````markdown
Imported from [issue #477](https://github.com/Knatte18/loomyard/issues/477).

## What happened

The step loops of two unrelated runs, in two worktrees, received SIGTERM one millisecond apart, and both runs halted `failed` with anomaly `interrupted-stop`.

```
lym shed: loop 5710038114deda6c received signal terminated and ends without an envelope
time=2026-12-16T13:58:54.837+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" loop_id=5710038114deda6c signal=terminated
```

```
lym shed: loop 3d25d5288f2b3b63 received signal terminated and ends without an envelope
time=2026-12-16T13:58:54.838+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" loop_id=3d25d5288f2b3b63 signal=terminated
```

One loop was running `Finalize`; the other had `Drift-Await` in flight with the status file reading `Weave`.

## Why it is abnormal

Something ended several runs' loops at once, and neither the halt reason nor the quoted loop log names the sender or the cause.
The notes do not show whether lym, the operator or the host sent the signal.

## What to do

- Find what signals step loops across worktrees at once (hub or driver restart, update, memory cap, a test reaching live processes).
- Record the cause where lym itself stops a loop, so the halt names it and a deliberate stop is not reported as a failure.

Provenance: account-ledger-lock-order/loom-halt-2.md, peer-ssh-entry-link/loom-halt.md
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-17): A loop lym ended on purpose halts as deliberate-stop

Decision: Keep the run state failed, so no driver restarts a loop lym meant to end. Classify such a halt as a new anomaly kind, deliberate-stop, instead of interrupted-stop, through a flag on the dead-loop envelope and a ClassifyHalt case. A signal from outside lym's process ends stays interrupted-stop, its halt naming that the sender was outside lym.

Rationale: It meets the entry's ask that a deliberate stop is not reported as a failure, with the smallest change and no risk of a re-step; leaving the status unwritten risks a restarted loop.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - go-driver-resteps-deliberate-stop (class design, severity MEDIUM, open in rounds 1)
  - no-test-joins-end-sequence-to-deliberate-halt (class scope, severity MEDIUM, open in rounds 1)
  - teardown-stop-not-classed-deliberate (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
