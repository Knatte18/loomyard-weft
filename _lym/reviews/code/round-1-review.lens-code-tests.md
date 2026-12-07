```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **The checkout cleanup never deletes the worktree's linked packages.** This is a data-loss guard. `TestTypeScriptRedFirstCallRun_RunsTheChangedTestFilesInACheckoutOfTheBase` checks after each exit-0 row that the worktree's `node_modules/.package-lock.json` still holds its text (`internal/gatecli/redfirsttypescript_integration_test.go`, the `if tt.wantExit == 0` block at diff piece 006 lines 800-804). Pinned.
2. **A checkout's tiers run no shared build unless the row sets `red_first_shared_build`.** Python's build is dropped there and dotnet's is kept. Two new rows in `TestPlanTierRuns` check this through `buildsFirst` (`internal/gatecli/tiers_test.go`, piece 007 lines 13-35). `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` still runs the dotnet build in the checkout end to end (`test_integration_test.go:1714`). Pinned.
3. **The test-side files keep their working-tree text and every other changed file keeps the base's text.** The TypeScript test-side rule covers files under a `test` directory. `typescriptTierRuns.run` compares the checkout with `checkoutFiles()`: `web/test/helpers.ts` must hold the head's text, `web/src/halve.ts` the base's, and the linked marker must be there (piece 006 lines 619-625 and 656-660). Pinned for TypeScript. The Python test still runs its own checkout check on the shared helper. Pinned.
4. **D10's judgement for red, green and unjudged, with classnames joined to a nested tier `dir`.** The rows cover failing, load error, passing, no JUnit file (exit 1), no test case, and a root mismatch with tier `dir` `.` against a recording whose paths are relative to `web`. All use real recordings under tier `dir` `web` (piece 006 lines 704-729). Pinned.
5. **The build in the worktree when nothing is installed.** It links on success, exits 1 when the build fails, and exits 1 naming the missing directory and the hub doc when the build makes none. TypeScript rows `AWorktreeWithNoNodeModulesBuildsThemThereAndLinksThem`, `ABuildThatFailsInTheWorktreeExitsOneNamingItsExit` and `ABuildThatMakesNoNodeModulesExitsOneNamingThem` cover it, as does the Python row `AWorktreeWithNoVirtualEnvironmentBuildsOneThereAndLinksIt` (piece 006 lines 730-742 and 363-368). Pinned.
6. **`python-checkout` gives the same results on the shared helper.** The existing `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` now calls `checkoutRedFirstCall.runPython`. No row or assertion was dropped: `headFiles(true)` keeps the `.venv` for every row that had it. Pinned, with no loosened check.
7. **Step 2's second clause: a test suite that records a failure no test case records reads red.** No test reaches the suite-only branch. Every vitest recording that fails also holds a failing test case, `vitest-load-error.xml` included. This is not critical, though: if the branch broke, the file would read unjudged, and that exit passes the red-first gate exactly as a red one does. So it lands no wrong code and gets no finding.
8. **The reader of the vitest recordings at tier0** (PATTERN-test-stand-ins). `TestRunTierReadsTheJUnitFile` (tier0, `tierrun_test.go:656`, rows 695-706) reads all four recordings. A contract test, `junit_integration_test.go:58-62`, re-records them from real vitest. Pinned.

**Findings**

- **LOW, design.** `internal/gateslot/config_test.go:1247-1252` (piece 008 lines 9-14). The new assertion pins the whole wording of the rendered line: `"- language: csharp, which a plan of the hub's dotnet row writes in its overview\n"`. That line is prose an agent reads, not data another module parses. The behaviour other code relies on is the plan language value `csharp`. Fix: assert that the first line of the rendered value names `csharp`, not its full sentence.

No narrow tests that one broad test could hold. The new cases are rows of the existing table tests, or of one new table test per red-first kind, which the acceptance criteria ask for.

Tool calls:
1. Grepped for which tests read the vitest recordings, and `junit_test.go`'s rows. My context had the recordings but not their tier0 reader or contract test.
2. Grepped `junit_integration_test.go` and `tierrun_test.go` for the vitest rows and their tiers, and listed the range's diff stat for those files. I needed to confirm the tier0 reader coverage and that the range left those tests unchanged.

I created no throwaway repositories.
