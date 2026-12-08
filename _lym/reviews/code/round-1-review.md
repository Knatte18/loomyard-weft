---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/gatecli/farmdotnet_integration_linux_test.go#farmRunOf
    summary: Both .NET farm tests no longer require the verdict record to come from the farm after a runner crash, a widened check that no Loosened-Check trailer in the range names with its measured cause.
    fix: "Leave the code as it is. Add a new commit (never amend) whose message carries a trailer `Loosened-Check:` naming the widened checks: the farm-host check on the verdict record of TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks and TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests, now met by the local rerun after a farm attempt with RunnerCrash set. Give the measured cause: gate runs whose farm attempt of these tests died with `Internal CLR error. (0x80131506)`, exit 134 SIGABRT, such as /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261208T073853Z-tier1-2469690.log, and the same crash off the farm in TestGateRedFirst_Dotnet's build in /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261207T152959Z-tier1-1154424.log."
---

### [MEDIUM] The loosened farm-host check carries no Loosened-Check trailer

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go:171-196`, and its use in `internal/gatecli/farmdotnetumask_integration_linux_test.go:28-33`.

**Issue:** At the review base, both tests asserted that the call's last record named the farm host.
After the change, when the farm attempt has `RunnerCrash` set, the verdict comes from the local rerun, which names no host.
The decision record's "No test seam" entry asks for this, and the gate logs hold a measured cause.
Still, no commit in the range carries the `Loosened-Check:` trailer that the rubric's "Loosened checks" bullet requires.
When no runner crash happens, both tests still require a passing farm attempt.
`farmRunOf` fails unless the call holds a record with `Host == r.machine`, and in that case the attempt is the verdict.
The only widening is the crash path.

## Rejected

- Focus 1, the concern that the crash branch cannot be reached because the verdict check asserts fields only a farm run has: not a defect. The local rerun's `Command` and `RunDir` come from the same `finishTierRun` code, which resolves `RunDir` against `request.root` (`internal/gatecli/tierrun.go:458-461`). So the packages test's `Command` and `RunDir` checks pass on the rerun's record.
- Focus 2, record order and `Rerun`: the crashed attempt is written through `writeRecord` with the call's id (`internal/gatecli/farmroute.go:427-430`, `internal/gatecli/run.go:857`). `rerunAfterFarm` then sets `Rerun` on the rerun's record (`internal/gatecli/farmroute.go:742`). `records()` sorts by `WaitStart`, and the rerun's wait start is later, so the rerun is last. The helper's check matches the gate.
- Focus 3, grouping by call id: every record goes through `writeRecord`, which sets `CallID`, and a refused call writes no record. Each call has its own id, so run 2's group leaves out run 1's records.
- Focus 4, dependencies sent before the command: `dependenciesSent` is set in `sendTree` before the worktree is sent and the run starts (`internal/gatecli/farmattempt.go:608-617`). It is recorded whatever the exit (`:716-719`), so the description's claim holds.
- Focus 6, the description's claims: the gate logs hold the `0x80131506` crash in the .NET farm tests' runs. The same crash is in `TestGateRedFirst_Dotnet`'s local build (`20261207T152959Z-tier1-1154424.log`), which supports "also seen off-farm". The diff touches only tests, so the door `two-way` and blast radius `tests` match it.
