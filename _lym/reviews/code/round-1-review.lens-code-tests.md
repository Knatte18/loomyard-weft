```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for a test that would fail if the behaviour broke.

**Critical behaviours and the tests that pin them**
1. The go-json counter records a skip whose test printed a missing-program line, and ignores a skip for another reason. Pinned by the new row of `TestCounters` (`internal/gatecli/counters_test.go:204-214`).
2. A farm attempt with a tool skip is rerun once on this machine. `TestFarmRerunCause` pins the decision (`internal/gatecli/farmroute_test.go:133-137`). `runFarm` reaches `rerunAfterFarm` through the existing path every rerun cause shares.
3. A pass with a tool skip is not recorded in the green record, so no later call carries it. This guards against carrying a false green, which lands unverified code. Nothing pins it:
   - no test drives `runGreenAware`'s `!end.toolSkipped` gate (`internal/gatecli/run.go:660`);
   - no test drives `report` setting `toolSkipped` from `result.toolSkips` (`internal/gatecli/run.go:805`).
4. The host in the summary line and the failure report. Not critical, since it is output only. Pinned anyway by `TestTierSummaryLine`, `TestRenderFailureReport` and `TestTierFailedRun_NamesTheModuleOfItsRunDirectory`.
5. `farmwire.RunEnv` is set on farm commands, and `farmkit.SkipInsideFarmRun` reads it. Not critical: if it broke, three tests would fail inside a farm run, and no wrong code would land. No finding.

The diff adds no narrow test that one broad test could hold. Each new case is a row in an existing table test.

**Findings**

- **Severity:** MEDIUM
  **Class:** design
  **Location:** `internal/gatecli/run.go:660` (with `internal/gatecli/run.go:805`)
  **Summary:** No test fails if a pass with a missing-program skip is recorded green and carried by the next call. This is the board entry's core demand ("never carry a pass as green when its tests skipped for a tool the chosen host lacks").
  - Today the only green-record tests are `TestGreenRunRecordPass` (`internal/gatecli/green_integration_test.go:17-40`), which calls `recordPass` directly and skips the gate, and `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass` (`internal/gatecli/test_integration_test.go:953`), which has no tool-skip case.
  - **Fix:** add a row or assertion to `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass`. A tier whose command prints go-json events of a test that skips with `dotnet is not on PATH` should exit 0 and leave no green entry, and the second call should run that tier again instead of carrying it.

No throwaway repositories created.

Tool calls:
1. Grepped `_test.go` files for `toolSkip`, `not on PATH`, `RunEnv` and `LYM_FARM_RUN`, and listed green-record test files, to find any test pinning the new behaviours. The manifest held no test files beyond the diff.
2. Listed the tests and rows of `green_integration_test.go`, to see whether the green-record test reaches `runGreenAware`.
3. Grepped gatecli tests for carry and green-record tests at call level, to name the broad test that should hold the missing row.
