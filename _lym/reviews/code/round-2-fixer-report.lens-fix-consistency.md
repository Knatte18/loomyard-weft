```yaml
lens: fix-consistency
outcome: reported
```

The marker is a real discrepancy. The other dotnet integration tests carry `//lym:only upkeep`, and the review's fix told the new test to carry it too.

**Task:** check the change set (commit 2a97f39ed, `internal/gatecli/farmdotnet_integration_linux_test.go`) for agreement with its surroundings.

**Findings**

1. **MEDIUM**: `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` has no `//lym:only upkeep` marker.
   - The review's `fix` says to use "build tag and //lym:only marker as TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks ... uses".
   - Every dotnet integration test in `internal/gatecli` carries `//lym:only upkeep`: `farmdotnet_integration_linux_test.go:230`, `dotnetfixture_integration_test.go:41` and `redfirstdotnet_integration_test.go:34`. The new test is the only dotnet test without it.
   - Without the marker, a `--gate upkeep` call, whose scope is the marked tests, holds the new test back, and its farm run goes unexercised there.
   - A marked test also needs no blank line between the marker and the `func` line. The new test's doc comment would need to place the marker last, as `only_test.go:41` shows. The marker line `//lym:only upkeep` must be the final comment line directly above `func`.

2. **LOW**: the file header comment is now partly stale.
   - It reads "runs a vstest tier of a C# fixture on a farm, and on this machine to compare".
   - The new test runs on the farm alone, under umask 077, with no local comparison. The header does not mention it.

3. **LOW**: the new test's doc comment does not start with the test name.
   - Other tests in the file also carry none, so this is a style point only. The comment states a constraint, not what the test does, so a reader of the test list learns nothing of its purpose.

**Checked, no finding**
- The `syscall` import is used. The file is `_linux_test`, so `syscall.Umask` is safe.
- The shared helper `newDotnetFarmRig` and the old test agree: the old test's locals `hubCache`, `restore` and `gate` are taken from the rig, and `rig.startFarm`, `rig.prime`, `rig.records` and `rig.machine` resolve through the embedded `*farmRig`.
- The tier1 test is unchanged in behaviour.

**Throwaway repositories:** none created.

**Tool calls**
1. `grep` for `lym:only` across the test files, plus `upkeep` in the gatecli and gateslot sources. My context lacked the marker's usage by the sibling dotnet tests and the meaning of the `upkeep` key.
