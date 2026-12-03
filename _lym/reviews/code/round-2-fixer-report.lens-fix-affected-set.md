```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: lens fix-affected-set for F1, the missing tier2 test that runs a .NET tier through a farm.

F1's premise is a set: the tests that run a .NET tier through a farm server. One search over `internal/gatecli/*_test.go` shows two such tests, both in `farmdotnet_integration_linux_test.go`.
- The tier1 `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` now uses `newDotnetFarmRig`.
- The new `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` is tier2, calls `syscall.Umask(0o077)` before `rig.startFarm`, and restores the umask in `t.Cleanup`.

No other test in the package starts a farm for the dotnet scoper. The other hits are `dotnetfixture_integration_test.go`, `cli_test.go` and `farmchoice_test.go`, and none of them starts a farm.

`requireDotnetTestPackages` is shared from `dotnetfixture_integration_test.go`. The refactor left its signature alone, so its other caller is unaffected.

I did not run anything, so whether the new test fails on the pre-fix code stays unverified. The fixer's gate run skipped it because dotnet is not on PATH, and the review's own unverified note about the farm's uid mapping still stands.

Tool calls:
1. grep for `farmDotnetFixture`, `newDotnetFarmRig`, `requireDotnetTestPackages`, `syscall.Umask` and `ScoperDotnet` across `internal/gatecli/*_test.go`, to check that no other dotnet-through-farm test or caller of the moved setup exists. My context did not hold the other test files in that package.

No throwaway repositories created.
