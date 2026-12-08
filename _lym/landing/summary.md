# Farm .NET fixture tests: judge the farm attempt, not the call's last run

`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` failed whenever the fixture's .NET runtime crashed on the farm.
After such a crash, with no failing test, the gate keeps the farm attempt's run record and reruns the tier on this machine.
Both tests read only the call's latest record, which is that rerun on this machine, so they reported that the run never went to the farm.

- The dotnet farm rig's `gate` call now returns every run record of the call, matched by call id, in write order.
- A new `farmRunOf` helper returns the call's farm attempt record, plus the record that holds the tier's verdict.
  The verdict comes from the farm attempt, unless that attempt crashed its test runner.
  A crashed attempt judges no code, so the verdict comes from the call's rerun on this machine, and the crash is logged.
  The helper fails the test when the call made no farm attempt, or when a crashed attempt has no rerun after it.
- The packages test reads the dependencies each run sent from the farm attempt, and the pass from the verdict record.
  The umask test reads the pass from the verdict record.

## Cause of the crash

The crash reports kept in the gate's logs show `Internal CLR error. (0x80131506)` (`System.ExecutionEngineException`) in the .NET 10.0.1526 SDK's own `dotnet.dll`.
The crashing process is MSBuild evaluating a project, inside JIT frames, not the test host.
The same crash also hit `TestGateRedFirst_Dotnet`'s build on the local machine, outside any farm,
so the farm's sandbox does not cause it.
Every recorded crash came while many parallel test packages loaded the host,
so it most likely comes from the runtime itself under load, which this repository cannot fix.

## Design decisions

- The crash is logged, not failed.
  The gate rules a crashed farm attempt as one that judges no code, and the tests follow that ruling,
  so a crashed run is verified only on this machine.
  A farm attempt that did not crash must still pass both tests on the farm.
- The dependencies a run sent are read from the farm attempt even when it crashed.
  The transfer happens before the command runs,
  so the second run still sends nothing, and the farm's package folder still holds exactly what was sent.
- No test can fail on the merge base for this fix, since only a runtime crash reaches this path.

## To check by hand

- No crash was reproduced, so the logged-crash path has not been seen to run.

## Merge danger

**Door:** two-way
**Blast radius:** tests
