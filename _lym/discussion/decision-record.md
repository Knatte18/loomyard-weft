## Goal

````markdown
Imported from [issue #311](https://github.com/Knatte18/loomyard/issues/311).

## What happened

A run halted `blocked` at `Darn-Write` when the writer reached `darn.writer_timeout_min` while it was still making progress.
The writer was supervising long-running work through background shells:
its session alternated between short turns and background waits until the deadline, with a turn less than 30 seconds before the stop.

The halt reason, as lym wrote it:

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m1s, limit 3h0m0s, last session state busy (cause background); way forward: run lym loom resume, which starts the row over in a fresh session
```

From the trace, with paths and shell commands removed:

```
10:08:09 shuttle: turn end waiting on background work
10:08:09 shuttle: session state state=busy cause=background loop=held
10:08:30 shuttle: run ended with background shells outstanding; the strand is left to its caller (two payload shells, outstanding 11m2s)
10:08:30 shuttle: run finished outcome=timeout cleanedUp=false
10:08:30 shuttle: stopping a strand live=true
10:08:31 shedadapters: chair died or timed out producer=Darn-Write outcome=timeout
```

The row was started again in a fresh session, which finished `done` after a further 2h19m.

## Why it is abnormal

The limit is a flat wall-clock budget, so time spent waiting on healthy background work counts like time spent working.
The trace shows no notice to the session or to its parent as the deadline approached, while a verify gate has such a notice through `darn.verify_budget_min`.
The session was therefore stopped with work in flight and no turn in which to record its state,
and the way forward starts the row over, which leaves the fresh session to find and take over what the first one started.

## What to do

- Give the parent, and the writer, a notice before `darn.writer_timeout_min` expires, so the limit can be raised or the state written down.
- Consider a way to extend the deadline of a running row.
- Consider treating a run that is waiting on live background shells differently at the deadline, or giving it one final turn to hand over.

## Provenance

Task slug `weaver-bench-revised`; notes: `loom-halt.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - deadline-line-retry-spacing-from-attempt-start (class design, severity MEDIUM, open in rounds 1)
  - deadline-line-retry-untested (class design, severity MEDIUM, open in rounds 1)
  - deadline-notice-pause-deferral-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
