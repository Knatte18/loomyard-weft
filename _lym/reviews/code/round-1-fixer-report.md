---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1: the `gate` closure of `newDotnetFarmRig` in `internal/gatecli/farmdotnet_integration_linux_test.go` now adds `rig.records(t)` to its exit-code `Fatalf`. Committed as `b041eefcb`.
  The change is a failure message only, so no assertion moved and no red-check applies.
  `go vet ./internal/gatecli` is clean.
- F2: `_lym/landing/summary.md` now names the two routes to an empty `Host` with `Rerun:true`, drops "a refusal", adds the tool-skip cause, and says "when the farm ran one".
  `lym loom validate-description` passes.
  The file lies under `_lym`, so it is not committed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings; one out-of-rubric note on a summary line past 120 characters, which I split at the clause boundary.
- fix-proposal: no findings.
- fix-affected-set: no findings; two similar `Fatalf` sites in other tests, `farmrun_integration_linux_test.go:286` and `farmmodules_integration_linux_test.go:140`, are outside the review's scope.

## Disputed

None.

## Deferred

None.

## Rulings

None.
