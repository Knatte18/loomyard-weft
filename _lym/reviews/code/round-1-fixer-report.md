---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed rule, that any last entry other than skipped is a finished verdict, is wrong for the run's first write, which moves the producer and records no entry, so a first step still in flight was reported as finished. A skip that also ends or pauses the run calls nothing, so it is not in flight either. The code keeps the proposed wording and handles both cases."
---

# Round 1 fixer report

## Changes

- `internal/shedverbs/loopwait.go`, `deadLoopStop`: a moved status file names its producer as the step in flight only when the history is empty (the run's first write),
  or when the last entry is `skipped` and the run is neither done nor paused.
  Any other move reports that the child finished a row and moved the status file, naming no step in flight.
  The "started at" clause is left out when the pid record holds no producer.
  The doc comment states the same rule.
- `internal/shedverbs/loopwait_test.go`: the cause table takes the last entry's outcome, the status file's state and a child with no recorded producer.
  The existing moved row now ends in a skip.
  New rows cover a verdict move, a skip that paused and the run's first write.
  The paused row checks only the stop's kind, since a stop writes only a running status failed.
- `_lym/landing/summary.md`: updated to the rule above and validated.

Red checks, each through tier0 on `TestUntilStop_DeadLoopStopsLoopExited`:

- With `movedInFlight` reduced to `moved`, `StatusMovedByTheChildsVerdict_NoStepInFlight` failed on the `AfterInterrupt` cause, which still said step B was in flight.
- With the empty-history and done/paused conditions removed, `StatusMovedByASkipThatPaused_NoStepInFlight` and `StatusMovedByTheRunsFirstWrite_ItsStepInFlight` failed the same way.

## Self-check

- fix-code-correctness, MEDIUM, a skip that ends or pauses the run still reports a row in flight: fixed differently (checks done and paused, not `running`).
- fix-code-correctness, LOW, the error line and way forward still name B in the verdict case: disputed.
- fix-code-consistency, LOW, the same error line: disputed (duplicate).
- fix-code-consistency, LOW, a skip that ends or pauses the run: fixed (duplicate).
- fix-proposal, BLOCKING, the run's first step reported as finished: fixed.
- fix-proposal, LOW, a skip that ends or pauses the run: fixed (duplicate).

One narrow case remains: when a skip routes to a row whose entry gate then fails to evaluate, the run is failed with the skip as its last entry,
and a loop killed before the child's exit is recorded still names that row as in flight.
A producer that returns an error after a skip leaves the same state and was in flight, so the status file cannot tell the two apart.

## Disputed

- The error line and way forward naming B (both lenses), ground `every fix worse`.
  B is the row the run stopped at and the one the re-run steps, so the failed stop and the interrupt policy are about B:
  `internal/shedverbs/loopwait.go:862-863` and `:897`.
  Naming the child's first row would point at a finished row, and `internal/shedverbs/loopwait_test.go:507` pins the status file's producer in the error.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
