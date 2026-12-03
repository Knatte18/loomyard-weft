```yaml
lens: code-tests
outcome: reported
```

Code-tests lens: for each critical behaviour the diff adds, I looked for a test that would fail if it broke.

**Behaviours and the tests that pin them**

1. **The run record's `sent_dependencies` key** (`internal/gatecli/farmattempt.go:469-471`, `internal/gateslot/runlog.go:114-116`): pinned by `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun` (`farmdotnet_integration_linux_test.go`, diff lines 356-364). Its first run asserts the literal sixteen-package list and its second asserts none. It reads the record back through `gateslot.ReadRunRecords`, so the JSON key is covered too.
   - The key is a diagnostic field. Breaking it lands no wrong code and corrupts no run state, so it is not critical.
   - Only the `upkeep` key runs that test, and only on a machine with dotnet. `TestWriteRunRecord` (`internal/gateslot/runlog_test.go:31-40`) and `TestFarmRunGetsTheModulesItLacks` (Go modules) leave the key unasserted. Under the rubric that is a missing test for a single key, so it is no finding.
2. **Second run sends nothing** (the farm's cache answers the second lease): pinned by the same subtest's second iteration, with `wantSent` nil. The follow-up lease case is already pinned by `TestFollowUpLeaseAnswersWhatTheEarlierRunLeftOnTheFarm` (`farmroute_test.go:74-97`).
3. **Missing NuGet package on this machine** (the NuGet archive refusal is turned into a fallback naming the package and `dotnet restore`): pinned by the `APackageThisMachineLacksFailsTheRunNamingIt` subtest (diff lines 333-351).
   - The generic fallback line overlaps `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere` (`farmmodules_integration_linux_test.go:177-187`).
   - The NuGet-specific "lacks Fixture.Words@1.0.0; way forward" line is new at gate level, and the board entry asks for it. It is no redundancy finding.
4. **Farm restores offline, and its results match the local run**: pinned by the `/proc` root read of the farm's cache against the literal list, and the record comparison with the local run (diff lines 365-374). The expected values come from a literal and from an independent local run, so neither is tautological.
5. **`requireDotnetTestPackages` extraction**: a pure move, exercised by both `TestGateTest_DotnetFixture` and the new test. Nothing new to pin.

There are no narrow tests to merge: the diff adds one test function with two ordered subtests that share one farm.

**Findings**

- **LOW, design.** `internal/gatecli/farmdotnet_integration_linux_test.go`, subtest `APackageThisMachineLacksFailsTheRunNamingIt`, diff lines 338-350.
  - The subtest's name says the missing package fails the run. It asserts exit 1, the fallback lines and `record.Host == ""`, but nothing ties the non-zero exit to the missing package.
  - Any other local failure would satisfy it, such as a build error or a test the fixture breaks.
  - Evidence: `gate(t, 1, farmHost...)` checks only the exit code. The record's `Failed` and `Discovered` counts and its output are never checked for the restore failure. The `local` baseline (diff lines 325-328) shows the same tier passes when the package is present.
  - Fix: assert that the record shows no test ran (`Discovered == 0`), or that the output holds the restore's error for `Fixture.Words`. Either ties the failure to the absent package.

No throwaway repositories were created.

Tool calls:
1. Searched the gatecli, farmlisten and farmserve tests for existing coverage of missing or sent dependencies; the manifest did not list those test files.
2. Listed the tests and subtests in `farmmodules_integration_linux_test.go` and `farmroute_test.go` to check whether the new test duplicates them; my context did not hold those files.
