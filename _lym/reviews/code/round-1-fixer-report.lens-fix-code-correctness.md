```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes (F2, F4, F8, F9 and the new tests) through the code-correctness lens.

**Findings**

1. **LOW**, `internal/gatecli/redfirstpython.go`, `judgePythonRedFirst` green branch (the new `ran` computation).
   - **Summary:** A changed test that only a `<skipped>` test case names counts as having run.
   - **Evidence:** `readJUnitResults` appends `testCase.node()` for every case, skipped included. In `passed.xml`, `test_skipped` is a skipped case.
   - **Consequence:** If a changed test is skipped on the base, for example by a skip marker, and the run exits 0, the call returns the green exit. That exit is the "does not show the bug" refusal.
   - **Weigh:** The review's F4 fix asked for "every test case", so this matches the proposal. It is the same gap F4 describes, left open for skipped cases.

2. **LOW**, `internal/gatecli/redfirstpython.go`, field doc of `pythonRedFirstCall.exportBase`.
   - **Summary:** The doc says "A test replaces it to stand in for the git read". After F3 only the tier0 export-failure row still does.
   - **Evidence:** The tier1 test passes `fabric.ExportCodeTreeAt`, as production does. The comment still reads as if tests normally replace it.

No other findings. Each point below was run step by step on a concrete input.

- **F4:**
  - With tiers `passed.xml` and changed `{test_adds, test_other}`, the green verdict's `ran` holds only `test_adds`. `unran` is `[test_other]`, so the call exits `RedFirstUnjudgedExit` naming that node. The tier1 row asserts this.
  - A red tier skips the check. An unjudged tier sets `unjudgedCode`, which also skips it. A no-test tier with a green tier lets `ran` through, and the check still applies.
- **F8:** A `no-tests.xml` run with exit 4 gives the "exited 4 before any test ran" reason, and exit 0 gives "ran none of them". The tier1 rows cover both, and the red-check failed the exit-4 row.
- **F9:**
  - Input: base `@parametrize([1,2])` on `class TestCalc`, head `[1,3]`. `headerStart` is the decorator line, and `header` is the tokens through the class line.
  - When each method's block closes, `stack` holds the enclosing class, so its header is prepended. The tokens differ, so both methods are changed.
  - `test_free` sits outside the class and is untouched. The red-check of that row failed with `nil` got.
  - A nested class prepends the outer header first, then the inner. Zero classes give a plain clone of the tokens.
- **F2:** `ConftestName` and `VenvDirName` have no other users that broke; vet passed on both packages. The `Long` help in `redfirst.go` still builds.
- **Tests:**
  - The tier1 rows pass with the real `ExportCodeTreeAt` and `commitTree`.
  - The tier0 rows exit before any tier run. `pythonTierRuns` records no tiers, and the worktree's `.venv` is kept, as `requirePythonCall` checks.
  - The F4 and F8 rows and the F9 row each failed under their breaks.
  - The summary line in the self-check passes: no restore left a break, and `git diff` was empty after the restores.
- **Callers:** `readJUnitResults` callers (`pytestcounter.go` and others) ignore the new `nodes` field, so none is affected.

Throwaway repositories created: none.

Tool calls made: none. My context held every changed file and the gate output.
