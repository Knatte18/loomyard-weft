```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A passing upkeep farm attempt with a skip for a carried program fails, with exit 1, outcome `failed`, and the line among the causes.** Pinned by `TestFailOnCarriedToolSkips`, row "a pass whose test skipped for a program of the farm config's toolchains fails" (`internal/gatecli/farmroute_test.go:229-231` at HEAD).
2. **The hub language's own program counts as carried (`farmPrograms` reading `cfg.Scoper`).** Pinned by `TestFailOnCarriedToolSkips`, row "a pass whose test skipped for the hub language's program fails".
3. **A skip for a program the farm run lacks still stands.** Pinned by `TestFailOnCarriedToolSkips`, rows "a pass whose test skipped for a program the farm run lacks stands" and "a test file's name is not read as the program".
4. **`skippedProgram` reads the program from the lookup-error, `no &lt;x&gt; binary on PATH` and `&lt;x&gt; toolchain not on PATH` forms.** Pinned by the three matching rows of `TestFailOnCarriedToolSkips`.
5. **A failing attempt keeps its own exit code.** Pinned by `TestFailOnCarriedToolSkips`, row "a failing run keeps its exit code".
6. **`runFarm` calls `failOnCarriedToolSkips` on a passing upkeep farm attempt, so the call exits non-zero and records no green pass.** No test. `farmroute.go:341-345` has no test that reaches it. The only tool-skip stand-in, `helperToolSkipEnv` (`test_integration_test.go:383-386`), is used by one subtest, and that subtest runs locally with no farm and no upkeep key (`test_integration_test.go:1063-1078`).
7. **A non-upkeep farm attempt with a carried-program skip is rerun locally rather than failed.** This is the order of `farmRerunCause` before `failOnCarriedToolSkips`. The `farmRerunCause` half is pinned by the existing `TestFarmRerunCause`. Nothing pins that the new check sits behind it.

**Findings**

- **LOW, design.** `internal/gatecli/farmroute.go:341-345`: nothing tests the wiring of `failOnCarriedToolSkips` into `runFarm`.
  - If the call were dropped or moved after `checkBudget`/`report`, the silent upkeep pass would come back undetected. That silent pass is the defect this task exists to end.
  - `TestFailOnCarriedToolSkips` exercises the function alone. The existing farm-skip stand-in, `test_integration_test.go:383-386` and `:1063-1078`, is never driven through a farm upkeep call.
  - Fix: add one row or assertion to an existing farm integration test that runs an upkeep call with `helperToolSkipEnv` and a carried program, expecting exit 1 and the failing line. Do not add a new test.
  - Severity is capped below BLOCKING. No data loss is involved, only a check that passes silently.
- **NIT, consistency.** `internal/gatecli/farmroute_test.go:238` (HEAD): the row "a test file's name is not read as the program" uses a `tmux` reason against a Go hub.
  - It passes for any parser that returns anything but `go` from that line. So it mostly repeats the "program the farm run lacks stands" row (`:233`) in the `not found on PATH` form.
  - A reason whose file name could be misread as the carried program would make the row test what its name says, for example `a_test.go:9: tmux not on PATH` with an expected exit of 0. Keeping the row as the `not found on` form, renamed to say so, would also work.

Not findings:
- There are no narrow tests to merge: every new case is a row in the one table test.
- Expected exits and lines are literals. `farmPrograms(tt.cfg)` supplies input only, so the test is not tautological.
- `TestFailOnCarriedToolSkips` does not duplicate `TestFarmRerunCause`, which covers a different function and decision.

Tool calls:
1. Grepped `gatecli` tests for upkeep-key and tool-skip use, to find any test that drives `runFarm` with a skip. The manifest held no test files beyond the diff's.
2. Read `test_integration_test.go:360-470` to see the tool-skip stand-in that grep surfaced.
3. Grepped for `helperToolSkipEnv` users, to find which tests drive the stand-in.
4. Read `test_integration_test.go:1030-1130`, that stand-in's one user, to check whether it runs on a farm or under upkeep.

I created no throwaway repository.
