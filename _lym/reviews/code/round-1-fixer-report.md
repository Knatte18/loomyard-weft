---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Skipped moves to Passed or Failed by the number of the farm's skips, not by the local run's pass count, which also counts subtests the farm already counted. The local launches are not appended to the record, since the record keeps the farm's host and internal/gatecli/report.go sums every launch of a record under that host."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

- F1: `runSkippedHere` fails the tier for every cause that keeps the moved tests from running here, and keeps the farm's skips.
  The doc comment, `farmdoc.go`, `docs/gate-farm.md` and the change description say so.
- F3: the upkeep stencil excuses skips for a program or host capability the farm lacks.
- F4, F5: `TestFallbacksOverAScriptedFarm` has rows for a moved test that fails here, one that skips here too, and one that gets no local slots.
  `runFallbackCase` asserts the end code against the last record's outcome, `end.toolSkipped`, and the failed count.
  The facts the review left unverified hold: `noLocalSlots` fails `acquireSlot` on this path.
  Red-checked at tier 1 with all three breaks applied at once; each new row ran and failed:
  - the failing row, with the local failure branch skipped, got code 0 and outcome passed;
  - the skips-again row, with the local skips dropped, got `toolSkipped` false and no "not carried" line;
  - the no-slots row, with the no-run branch not failing the result, got code 0 and `toolSkipped` false.
- F6: `skippedTestsRun` inserts the selection before the first `-args` or `--args`.
- F7: the build-failure line names the build log.
- F8: the record's counts move as the disposition says. `WallSec` stays the farm's, which F8's `fix` key did not ask to change.
- F9, F10, F11: the wording names a program or host capability.
  `runGreenAware`'s doc comment had the same stale wording as F10 and is corrected too.
- From the self-check: a failure of the moved tests, or their not running, is listed in the failure report as this machine's.
  It is not listed as the farm machine's.

F8's count moves and the failure report's header have no test assertion.

Tier 1 passed for `internal/gatecli`, `internal/gatecore` and `internal/dobbyengine`, and again for `internal/gatecli` after the self-check fixes.
`TestVitestJUnitContract` skipped in those runs, since `node` is not on PATH.

## Self-check

- fix-code-correctness, MEDIUM, failure report names the farm for a local failure: fixed.
- fix-proposal, LOW, the same defect: fixed with the entry above.
- fix-consistency, LOW, change description says one new test row: fixed.
- fix-consistency, LOW, local launches summed under the farm host: fixed differently, by not appending them (see F8).
- fix-affected-set, LOW, stale `toolSkipsStand` comment in `farmroute_test.go`: fixed.

## Disputed

## Deferred

## Rulings
