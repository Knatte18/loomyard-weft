```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, name the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **The farm decision is unchanged by the bool→reason rework, so no run is newly sent to the farm or newly kept local.**
   `TestFarmBar` (`internal/gatecli/farmroute_test.go:17-77`) pins it.
   Every old row is kept with the same outcome, with `true`→`""` and `false`→a reason.
   New rows cover `gate.farm.enabled` false, an empty `gate.farm.listen`, another counter, `shared_build`, `memory_mb`, and the `NoFarm` override by `--host farm`.
   The `e.pool == nil`, `e.inherited` and `copies != 0` cases have no row, and neither TestFarmRoute nor TestFarmBar ever had one.
   Each is a single case, so this is no finding.
2. **The reason text names the rule and its full gate.yaml key, including the `shared_build` case from the board entry.**
   `TestFarmBar` pins it with exact-equality literal expected strings (`farmroute_test.go:127-150`), so the test is not tautological.
3. **A `--host farm` or `beam.gate_host: farm` call prints a line when a tier run stays local, and an auto or local call does not.**
   This is the bug the board entry reports, and it broke before.
   **No test pins it.**
   `TestFarmBar` checks only the returned reason.
   No test reaches the `printLine` in `runGreenAware` (`run.go:612-615`) or the `asksForFarm` gate (`farmroute.go:166-168`).
   The only test reading this text asserts its *absence*, in a refusal case (`farmdotnet_integration_linux_test.go:224`).
   The routing integration test asserts the line only for the pre-existing fallback after placement (`farmroute_integration_linux_test.go:104`).
   If the gate were deleted or inverted, the print would go silent again or become noise under auto, and every test would still pass.
4. **Loosened checks:** none. Every assertion still uses exact equality, and every old row is kept.
5. **Narrow tests that one broad test could hold:** none. The new cases are rows in the existing table, not tests of their own.

**Findings:**

- **MEDIUM**, class `design`, at `internal/gatecli/run.go:612-615` and `internal/gatecli/farmroute.go:166-168`.
  - **Summary:** No test pins the fixed behaviour, which is printing why a farm-asked tier run stays local, and printing nothing for an auto or local call.
  - **Why it matters:** That silence was the reported defect.
  - **Evidence:** `farmroute_test.go:71` calls only `farmBar`. `farmroute_integration_linux_test.go:104` asserts only the line for the placement fallback. `farmdotnet_integration_linux_test.go:224` asserts only the line's absence.
  - **Fix:** Add one row to an existing test instead of a new test. `TestRunFarmFallsBackAndRerunsLocally` already carries `wantLine` and a farm rig. The row would run a `shared_build` tier with `--host farm` and expect `runs on this machine, not the farm: gate.tiers.tier0.shared_build is true`. Add, or reuse, an assertion that an auto call on the same tier prints no such line.

**Tool calls:**

- Grep of the farm integration tests for `--host`, `shared_build` and "not the farm": the manifest did not say whether any test asserts the new line.
- Read of the `TestRunFarmFallsBackAndRerunsLocally` table and the dotnet `--host farm` subtest: to check whether either one pins the print.

I created no throwaway repositories.
