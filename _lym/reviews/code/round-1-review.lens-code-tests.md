```yaml
lens: code-tests
outcome: reported
```

Task: review the stopclass diff under the code-tests lens, mapping each behaviour the diff adds to the test row that would fail if it broke.

**Per behaviour, the test that pins it**

- Each class's verdict at halts one to three, at each level: `TestSettle_TableRows` (`internal/stopclass/stopclass_test.go:279-323`). The rows are only those written in its `tests` slice.
- `Decision.Bound` on every return path, the early operator return included: `TestSettle_TableRows`, which checks `got.Bound != tt.bound` on every cell (`stopclass_test.go:312`).
- No class reaches `operator` at `false`: the `LevelOff` cells of every grid, plus the extra `Settle(class, LevelOff, 9, 9)` check (`stopclass_test.go:318`).
- The operator case is read before lym's bound: `ThirdHaltOutranksLymBound` (`stopclass_test.go:339`).
- The third-halt case uses `>=`, not `==`: `FourthHaltStaysSevere` (`stopclass_test.go:340`).
- `LevelOff` skips the operator case even at the third halt: `ThirdHaltAtLevelOffLeavesLymBound` (`stopclass_test.go:341`).
- lym's bound is read before the orch: `LymBoundOutranksOrch` (`stopclass_test.go:342`).
- The bound compares with `<`, not `<=`: the second-halt cells of the `retriedOnce` grid (`Settle(…, 2, 1)` → orch), and `PastLymBoundGoesToOrch`.
- The `BoundUnlimited` path: the `waited` grid and `WaitIgnoresHaltCount`.
- `operatorAlways` and `operatorNever`: the `alwaysSevere` and `orchOnly` grids.
- Imports only the standard library: `TestLeafInvariant_StandardLibraryOnly` (`leaf_enforcement_test.go:55`).
- "Does no I/O": no test. `AssertImportAllowlist` admits all of the standard library, `os` included (`scankit.go:407-438`). The PATTERN index line for leaf-packages carries no "(test)" mark, so review holds this line. I raise no finding.
- Panics on an unknown class or level: no test. I raise no finding: this is internal misuse, which the testing rules exclude.
- The string values of `Level` ("false", "true", "unattended"), of `Verdict` ("lym", "orch", "operator") and of the `Class` stamps: none (finding 1).
- Every class in `table` is covered by the test: none (finding 2).

**Findings**

1. MEDIUM, design. `internal/stopclass/stopclass_test.go` (whole file).
   - Summary: no test pins the `Level` string values that the Exports contract fixes. Every test uses the constants, so changing `LevelOn` to `"on"` would pass the whole suite. It would also silently break the `stopclass.Level(level)` conversion from `dobbyengine.AutonomyLevel`, whose values are `beamsetting.AutonomyOff`/`On`/`Unattended` = "false"/"true"/"unattended".
   - The `Verdict` values have the same gap. D7's hand-back writes them as `settle: orch` / `settle: operator`, and the doc comments call them recorded stamps.
   - Fix: add a contract row that asserts each `Level` constant against literals "false", "true" and "unattended", or against `beamsetting`'s constants. A test file may import them, since the allowlist scans production files only. Add the same kind of row for each `Verdict` constant.
   - Evidence: `internal/stopclass/stopclass.go:118-125` and `:131-139`; `internal/beamsetting/beamsetting.go:59-65`; `internal/dobbyengine/config.go:44-50`; decision-record.md:7 (Exports).

2. MEDIUM, design. `internal/stopclass/stopclass_test.go:283-304`.
   - Summary: `TestSettle_TableRows` iterates its own hand-written slice, not `table`. A class later added to `table` or to the constants, but not to the test, gets no check, so nothing holds the acceptance criterion "every class".
   - Fix: expose the table's classes through `export_test.go`, for example `var Classes = func() []Class {…}` built from `table`. Then assert that the test's rows and that set are equal.
   - Evidence: `stopclass.go:174-191`; decision-record.md:108.

3. LOW, consistency (test economy). `internal/stopclass/stopclass_test.go:343-344`.
   - Summary: two rows of `TestSettle_ReadsOperatorThenLymThenOrch` duplicate coverage that `TestSettle_TableRows` already has.
   - `PastLymBoundGoesToOrch` (bounce-budget, unattended, 1, 1 → orch) takes the same branch as the bounce-budget grid cell `Settle(…, unattended, 2, 1)` → orch.
   - `WaitIgnoresHaltCount` (pause, unattended, 5, 5 → lym) takes the same unlimited branch as the pause grid cell at halt 3 (`operatorNever`, so the halt count is never read).
   - Fix: drop both rows, or change them to inputs the grid cannot reach.
   - Evidence: `stopclass_test.go:246-262`, `:288-289`, `:343-344`; `stopclass.go:206-215`.

Tool calls: none. My context already held every file this lens needed.
