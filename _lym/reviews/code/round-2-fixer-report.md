---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed AutonomyWithRefusalFromBoard takes a readTasks func instead of a tasks slice, so a failed tick read goes through the autonomy read-failure warning once per episode and an empty slug reads no board."
---

## Changes

- F1 (commit `ffcba5e53`, comment follow-up in the same files):
  - `internal/hubgeom/autonomy.go`: `AutonomyWithRefusalFromBoard(location, slug, readTasks)` added; `AutonomyWithRefusal` and it share one body, differing in how the chain is built.
  - `internal/beamcli/dobbydeps.go`: `tickBoard` is safe for concurrent use and gains `readTasks`; `runAutonomyStamps` gains `tick`, `levelInTick` and `readLevelInTick`; the `Runs` and `RunsOf` seams and `Severe.Level` read through them.
    `stamp` keeps its per-call read: whether every stamp call runs inside a tick stays unverified.
  - `internal/beamcli/dobbydeps_integration_test.go`: `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` gains `Severe.Level` assertions, one within the tick that kept its reading after the board changed and one after `TickStarts`.
  - Red-check: with `Severe.Level` pointed back at the per-call read, that test failed at `dobbydeps_integration_test.go:1002` (got "full", want "false") under `lym gate test --tier 1`. The break was restored.

- Gate repair (outside the findings): the verify run failed `TestReconcileOrigin_EndedRuns` with "ls-remote calls = 1; want 2".
  The reconcile runs its two `ls-remote` calls in separate goroutines, and the test's call hook incremented a plain `int`, so an increment could be lost.
  `internal/boardengine/originreconcile_integration_test.go` now counts them with `atomic.Int32`, in that test and in the Bolt replay test with the same counter.
  The failure was a race, so it has no deterministic red-check; the tests pass under `lym gate test --tier 1`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal: LOW, the `Runs` seam also runs from the loop's heartbeat outside a tick, so the `levelInTick` comment was wrong. Fixed: the comment now says a level read between ticks may be one tick old.
- fix-proposal: LOW, the `readTasks` func deviation is sound. No change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
