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
  - id: F5
    disposition: fixed
---

## Changes

Commit `2b92ab238` fixes F1 to F5, which form one group through `_lym/landing/summary.md` and `test_integration_test.go`.
Commit `0a0c23129` carries one self-check finding.

- **F1.** Restored the "a dotnet scope that selected no test class…" step as the first step of `TestGateTest_DotnetBuildStep`, as it stood at `56809e88`, and the first doc line.
  The description's dropped-steps bullet for it is gone, and it says "Four flow-test steps".
- **F2.** Moved `runningGate.standIn`, the gate's wait record wait (now `awaitChange(f.waitDir, nil, …)` with a `t.Fatal` on timeout), and "the call's fresh run" onto file events.
  Reworded `eventually`'s doc line and the description's bullet.
  The self-check moved `detachRig.waitInvocations` too, since it reads the same record file.
- **F3.** Added the sleep-sampler note to the description's Result section.
- **F4.** Reworded the `waitFarmStatus` doc and the description bullet.
- **F5.** `awaitChange` reads `holds` every 10 ms while no watch can be set, and its doc says so.

Checks: `lym loom validate-description` and `lym loom lint-comments` pass, `go vet ./internal/gatecli` passes, and `lym gate test --guards ./internal/gatecli` and `lym gate test --tier 2 ./internal/gatecli` pass with no failures.
Not red-checked: the restored F1 step, which is the text it had before and passed at `56809e88`, and the wait helpers, which assert nothing of their own.

## Self-check

- fix-code-correctness, LOW: the Result figures predate the restored step. Fixed: the description says so.
- fix-code-correctness, LOW: the `TestPlanTierRuns` bullet and the wait list were stale. Fixed: the bullet names the restore and the list holds the stand-in record and wait record.
- fix-code-consistency, LOW: `waitInvocations` still polled on `eventually`. Fixed in `0a0c23129`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
