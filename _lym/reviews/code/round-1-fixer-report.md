---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (commit `35b95218f`, with F2): in `internal/reedengine/downforcekill_integration_test.go` the immune shell writes its `$$` to the ready file.
  The test waits for a whole positive pid, asserts that pid is alive before `Down` and gone after it, and keeps the loop over the engine's pids.
  The proposed separate parse-error failure is folded into the wait, which retries until the file parses.
  The unverified fact holds: see the first red check.
- **F2** (commit `35b95218f`): the test fails before `Down` when the late file already exists.
- **F3**: `_lym/landing/summary.md` now states what the test asserts.
  `lym loom validate-description` passes after the last edit.
  Not committed, since it is a `_lym` path.
- **F4** (commit `50015f886`): replaced the first line of the `reapExitTimeout` doc; `go vet ./internal/reedengine` passes.

`TestDown_ForceKillsHangupImmunePaneChildren` passes in tier2 with the F1 and F2 changes.

Red checks of that test in tier2, each with temporary code that was removed before the commit:

- With the force-kill in `reapPIDsBy` skipped, it ran and failed: the immune shell pid, the same pid from the engine's snapshot and the late member were all still running after `Down`.
  A temporary cleanup killed the survivors.
- With the payload also forking a late child before it recorded its pid, it ran and failed with "late child already forked before Down".

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the new `_lym/landing/summary.md` sentence broke a line inside a list; fixed, by splitting it into shorter sentences.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
