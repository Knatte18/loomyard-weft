---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff no longer calls t.Parallel, its doc says it runs alone because the limit is process-wide, and a t.Cleanup restores the limit read into coreLimit. Go releases paused parallel top-level tests only after the sequential ones end, so TestExitCodeOf's crashing shells never see the 0."
  - id: F2
    status: resolved
    answer: "The fixed-differently key holds. callRun adds GuardStep and ScopeForm to CallID and Tier, so a guard step of the same tier still counts. The vet step's scopeForm is scopeVet, so the vet step counts too. Only retryTier and rerunAfterFarm set Rerun. The rerun set leaves out abandoned, no-verdict and build reruns, so the first attempt still counts when the rerun gave no verdict. The replaced attempt still dates the call. TestGateReport's c6 rows pin both."
  - id: F3
    status: resolved
    answer: Each row now runs in sequence and lowers the soft limit to 0 before tt.run, so a row sees 1 only when its own spawn path sets it.
  - id: F4
    status: resolved
    answer: "internal/gatecli/doc.go now reads 'Inside a hub the run records live in the hub's gate run directory', matching runLogDirOf."
  - id: F5
    status: resolved
    answer: "Both package docs now say 'or the hard limit when that is lower' and bound the no-dump claim to the 1-byte limit."
---

No new finding.

## What I checked

- Call counts in `runReport` (`internal/gatecli/report.go`).
  The first attempt that `retryTier` writes through `recordFirst` and the `Rerun` record share `callRunOf`'s key.
  So do the farm attempt that `farmattempt.go` writes and the local rerun from `rerunAfterFarm`.
  Neither `runSkippedHere`'s `rerunOnLocalSlots` nor the budget re-run writes a record of its own, so neither double counts.
  A rerun that is abandoned, gives no verdict or is a build stays out of the `rerun` set, and the first attempt then counts.
  When the farm attempt gave no verdict, the existing `continue` already drops it.
  `call.start` takes the earliest kept start, the replaced attempt's included.
  The help text, the `runReport` doc and `internal/gatecli/doc.go` say the same.
- Core limit.
  `gaterun.NewShellChild` is the only shell starter for the tier, the build and the red-first checkout.
  On Linux the scoped path runs `systemd-run --scope`, and the area capper starts the shell through the caller's `start`.
  Both fork from the gate process, so the shell inherits the 1-byte soft limit.
  `TestExitCodeOf` and gaterun's `TestRunAttempt` start their crashing shells from a test process that inherited 1 from the gate's shell.
- Ran `lym gate test --tier 0 --tier 1 ./internal/gatecli -- -run 'TestGateReport|TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff|TestExitCodeOf'`.
  It passed on the farm with 18 discovered, 17 passed and 1 skipped.
  The skip is `ATiersShellByDefault`, because the process already runs at nice 10.
  On the farm the hard limit is 1, so the rows still compare against `1 1` after each one lowers the soft limit to 0.
