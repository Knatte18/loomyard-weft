---
dispositions:
  - id: F1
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
    disposition: fixed
  - id: F9
    disposition: fixed
---

F2 and F3 are `decision`-class and held by the parent; they are left out.

## Changes

- F1 and F4, commit `fea582f51`: `detachfront_integration_test.go` takes `holdHeavyTree(t, gateTreeUnits)` before `started := time.Now()` in the failed-launch subtest.
  The commit carries the `Root-Cause:` trailer naming the memory defect alone.
- F5, commit `9ef255b2f`: `scopes_integration_test.go` holds a unit right after `newScopesHub` in the in-process `RunGate` subtest.
- F6, commit `c1c8a2114`: `farmattempt_integration_linux_test.go` holds `2*farmTreeUnits` before `shared := newFarmRig(t)`.
- F7, commit `434b5b951`: `farmroute_integration_linux_test.go` prints `stderr` in the two-record host check.
- F8, commit `9f0161946`: `waitFarmStatus` runs its own 30 s / 10 ms loop and prints the last status on timeout.
- F9, commit `2a55f3cae`: `CopyExecutable`'s doc names the mode as applied only on creation (the doc sat at line 261, not 44).

No assertion was added, moved or loosened, so no red-check applies.
`go vet ./internal/gatecli ./internal/testkit/lymbin` compiled clean.
No gate tier was run.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings; left unchecked `farmattempt_integration_linux_test.go:181` and `:269`, which the review did not name.

## Disputed

None.

## Deferred

None.

## Rulings

None.
