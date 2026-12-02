```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that fails if it breaks.

**Per behaviour, the test that pins it**

1. When `begin`'s `CreateTemp` fails, the connection now closes after `updateRetryAfter`. Pinned by `TestACallerRefusedForAWhileIsClosedWhenTheRefusalLifts/WhoseUpdateTheFarmCannotReceive` (update_test.go:302-304, 334-343). The new refusal text is not asserted, which fits the broad-refusal rule.
2. When `swap`'s rename fails, `swap` returns `retryAt` and `await` closes the connection then (update.go:421-436, 335-337). **None.**
3. `updateRecord.refuse` drops the oldest build past the bound, and re-recording a build updates its cause and moves it to the newest slot. Pinned by `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound` (update_test.go:229-255).
4. `updateRefusal` looks through every refused build, not only the first. Pinned by the `TestUpdateRefusal/EachRefusedBuildNamesItsOwnCause` row (update_test.go:221). It is not redundant with item 3, because that test calls `record.refusal` directly.
5. The probe-failure path in `swap` and `restorePrevious` now writes through `refuse`. The read side is pinned by `TestACallerOfAnotherBuildIsGrantedNoRun`. The no-previous case is pinned by `TestRestorePreviousWithNoPreviousBinaryRestoresNothing`, whose assertion went from `!= ""` to `len != 0`, which is equivalent and not loosened.
6. `farmTierRun` reads the count for the farm machine and falls back to threads for another farm. Pinned by `TestFarmTierRun` rows `AnEntryForTheTierOnThisFarmBeatsTheThreads` and `AnEntryForAnotherFarmLeavesTheThreads` (farmattempt_test.go:66-68).
7. The farm machine name travels `placed` → `placement.farmMachine` → `runFarm` → `farmTierRun` (farmchoice.go:106, run.go:747, farmroute.go:135). **None.** No gatecli test references `farmMachine`, `placed(` or `runFarm(`.
8. Config decode:
   - Per-farm counts, including a count `--set` wrote as a string, are pinned by the TestLoadConfig row "farm tier_parallel loads a count per farm machine…" (config_test.go:369-375).
   - The undeclared-tier drop and the rule that a farm left empty is omitted are pinned by "…undeclared tier loads and is dropped" (config_test.go:378).
   - A count below 1 is pinned by "farm tier_parallel 0" (config_test.go:379).
   - The refusal of the old tier-only shape is pinned by "farm tier_parallel keyed by tier alone" (config_test.go:380-383).
9. The `OpenMapShapes` entry lets `--set farm.tier_parallel.&lt;farm machine&gt;.tier1=8` reach a single count (config.go:229). **None.** The configcli tests set only `tier_parallel.tier0`, and the `yamlengine` shaped-set tests cover only `tiers` and `build`.
10. The update record's JSON key moved from `refused`/`cause` to `refused_builds`, so an old record's refusal is forgotten. None, and this is no finding: it is not critical, and the build is refused again at its next update.
11. Loosened checks: none. The bound test became a table with the same assertions, and the farm config rows were rekeyed with their assertions intact.

**Findings**

- **MEDIUM**, design, `internal/farmserve/update.go:335`
  - Summary: the retry close after `swap`'s two rename failures has no test.
  - Why it matters: this is the defect the `Root-Cause` trailer names, where the connection stayed open and the update was never resent. If `await` dropped `p.conn.closeAt(retryAt)`, or `swap` returned a zero `retryAt`, no test would fail, because the only new row (update_test.go:302) reaches `begin` alone.
  - Fix: add a row that makes the rename into the install directory fail after a passing probe, and check that the caller's connection closes after `updateRetryAfter`.
  - Evidence: update.go:421-436 and 333-337; update_test.go:297-305.
- **LOW**, design, `internal/gatecli/farmchoice.go:106`
  - Summary: no test checks that the held farm's machine name reaches `farmTierRun`.
  - Why it matters: if `placed` left out `farmMachine: view.machine`, or `runGreenAware` passed the wrong field, every per-farm override would be ignored without notice. `TestFarmTierRun` passes `"septim"` directly (farmattempt_test.go:132).
  - Rubric caveat: no run breaks or loses data, so the rubric may count this as an ordinary single case and no finding.
- **LOW**, design, `internal/gateslot/config.go:229`
  - Summary: no test covers the new open-map shape, which is what lets `lym config gate --layer machine --set farm.tier_parallel.&lt;farm machine&gt;.tier1=8` (docs/gate-farm.md:15) write a single count.
  - Evidence: the configcli tests cover only `tier_parallel.tier0` (configcli_test.go:1811, configcli_integration_test.go:217), and `yamlengine` set_test.go:54 shapes only `tiers` and `build`.
  - Rubric caveat: the same as the finding above.
- **NIT**, design, `internal/farmserve/update_test.go:304`
  - Summary: the expected wait is the `updateRetryAfter` constant taken from the code under test, so changing the span still passes.
  - Fix: a `5 * time.Minute` literal would pin the span.

Outside my lens: the test row at config_test.go:381-382 pins the error example `gate.farm.tier_parallel.tier1.tier1`, which puts the tier name where the farm machine name belongs. That belongs to the correctness and affected-set lenses.

I created no throwaway repositories.

**Tool calls**
1. A grep of update_test.go and the gatecli tests for `swap`, rename-failure, placement and `runFarm` tests, and of configcli/yamlengine tests for `tier_parallel` sets. My context did not list the test functions or the config set tests.
2. A read of the `OpenMapShapes` doc in configengine/layers.go:70-80, plus a grep for shaped-set tests in yamlengine and configengine. My context did not show what the shape entry enables or whether a test covers it.
