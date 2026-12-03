```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it.

**Per critical behaviour, the test that pins it**

1. **The farm row reads `on` with no listener address** (`internal/hubgeom/beammodes.go` `farmText`).
   - Pinned by `TestBeamModes` (`internal/hubgeom/beammodes_integration_test.go:98-102`, `:143`, `:149`).
   - The test enables the farm at the hub default layer and pairs `farm: listen: 0.0.0.0:45027` in the machine file.
   - It expects `Farm: SettingValue{Value: "on"}` and compares the whole struct with `cmp.Diff` (`:149`).
   - If the address came back, `Value` would be `on, listening at 0.0.0.0:45027` and the test would fail.
2. **The farm row reads `off` when the farm is disabled.** No test now pins it: the diff turned the `off` expectation in `TestBeamModes` into `on`.
   - This is a two-line branch that writes no address in either form, and it neither loses data nor corrupts a record.
   - Under the lens rule, a missing single-branch case is no finding.
3. **An enabled farm with no listener paired reads `on`.** No test pins it. It is a single branch with no leak path and is not critical, so no finding.
4. **The rendered README carries no account usage, reset times or warnings.**
   - Pinned at compile time. `HubSettings.Accounts`, `HubAccounts` and `accountRows` are deleted, so `hubSettingsTable` has no data path for account rows.
   - The surviving rows are a fixed literal list in `internal/boardengine/beammodes.go` (`hubSettingsTable`).
   - The type system rules the leak out, so a render-level absence test would be a layout assertion on human-read output, which the testing rules exclude. No finding.
5. **A failed gate config read still costs only the farm cell.** `TestBeamModes_AFailedReadCostsItsOwnValue` still expects `Farm: unread` (`:264`, compared at `:272`). Only its account expectation was dropped, and that went with the deleted field, so no check was loosened. Covered.

**Narrow tests and redundancy:** the diff adds no new test. It extends `TestBeamModes`, the existing broad test, with the farm-on and listener setup, so there is no narrow-test or redundancy finding.

**Loosened checks:** the dropped account `Warnings` expectations in both tests went with the deleted `HubSettings.Accounts` field, so no surviving behaviour lost its assertion. Not a loosened check.

**Findings:** none.

**Tool calls:**
1. Grepped `internal/hubgeom/beammodes_integration_test.go` and the boardengine and hubgeom tests for how `TestBeamModes` compares its result and for test references to the farm text or account rows. My context had the diff hunks but not the comparison call or any remaining test references.

I created no throwaway repositories.
