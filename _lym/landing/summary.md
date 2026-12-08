# Farm .NET fixture tests: judge the farm attempt, not the last run

`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` failed when the fixture's `dotnet test` crashed on the farm with `Internal CLR error. (0x80131506)`, exit 134 (SIGABRT).
A crashed test runner with no failing test judges no code, so the gate reran tier0 on the local machine, where it passed.
The test then read only the hub's latest run record, the local rerun's, and failed its check that the run went to the farm.
`TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` has the same defect.

The crash is the .NET runtime itself under load, not the farm sandbox:
the same `0x80131506` crash also shows up off the farm, in the local build of `TestGateRedFirst_Dotnet`.
No test can force such a crash, so the fix changes how the two tests read a gate call's records rather than the gate.

## What changes

Both tests live in `internal/gatecli`, and only test code changes.

- The rig's `gate` helper returns every run record of the call, the records that share the latest record's `CallID`, in the order written, instead of the hub's latest record alone.
- A new helper, `dotnetFarmRig.farmRunOf`, picks from those records the farm attempt, the record whose `Host` is the farm machine, and the record holding the tier's verdict:
  - with no runner crash, the farm attempt is the verdict, so a normal run must still pass on the farm;
  - when the farm attempt has `RunnerCrash` set, the call's last record must be a `Rerun` that follows it, and that rerun holds the verdict; the crash is logged with `t.Logf`, not failed;
  - the test fails, printing the call's output, when the call made no farm attempt or a crashed attempt had no rerun.
- The packages test checks the sent dependencies on the farm attempt, which records them before its command runs, and checks the pass counts, command and run directory on the verdict.
- The umask test checks the pass counts on the verdict.

## To check by hand

- Both tests no longer require the verdict record to come from the farm when the farm attempt crashed its test runner (`farmRunOf` in `internal/gatecli/farmdotnet_integration_linux_test.go`, used by `internal/gatecli/farmdotnetumask_integration_linux_test.go`).
  The local rerun then meets the check.
  Confirm this widening is acceptable: the farm must still be attempted, and a farm attempt that does not crash must pass on the farm.
- The crash path, a farm attempt with `RunnerCrash` set followed by a local rerun, cannot be forced by a test and was not run; read `farmRunOf`'s crash branch against the gate's rerun, where the rerun's record is written last with `Rerun` set.

## Merge danger

**Door:** two-way
**Blast radius:** tests
