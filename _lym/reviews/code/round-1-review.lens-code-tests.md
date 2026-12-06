```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, name the test that pins it, and flag narrow tests that one broad test could hold.

## Per critical behaviour, the test that pins it

1. **The worktree's `.venv` survives the checkout's removal** (data loss if the cleanup reached through the link). Pinned by `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase`, which asserts that `app/.venv/pyvenv.cfg` is kept after every row (redfirstpython_test.go:284-286).
2. **The checkout holds the base's production code and the head's test-side text, with `.venv` linked** (a wrong mix gives a wrong verdict). Pinned by the same test's `runTiers` check of `calc.py`=base, `test_calc.py`=head, `data.json`=head and `.venv` (redfirstpython_test.go:255-261).
3. **Red, green and unjudged verdicts from the JUnit file at any exit code, including a collection error** (a false red lets an unproven fix through). Pinned by `TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun`, with the run-test rows at redfirstpython_test.go:148-167.
4. **`junitNamesTest` does not match another module's test of the same name, or another file's collection error** (a false red). Pinned by the rows `ANameOfAnotherModuleOfTheSameTestNameJudgedNone` (redfirstpython_test.go:93-98) and `ACollectionErrorOfTheTestsFileMakesItsTestsRed`, which wants `adds` not red (redfirstpython_test.go:82-85).
5. **Each tier run gets its own JUnit file outside the checkout, and one red tier decides.** Pinned by the run test's assertions at redfirstpython_test.go:248-254 and the row `EachTierRunsOnceWithItsOwnJUnitFileAndOneRedTierDecides`.
6. **`ChangedTests` detects body, decorator and number-literal changes but not comment or blank-line edits.** The number-literal fix broke before (commit 599c899). Pinned by `TestChangedTests` rows `AChangedBodyChangesItsTest`, which changes only numbers (changedtests_test.go:254-258), and `AChangedDecoratorChangesItsTest`.
7. **`DeriveCards` selects the tests that a seed's file or module reaches** (under-selection on a card gate). Pinned by `TestDeriveCards` (derive_test.go:439-510).
8. **`CardPythonSeeds` maps refs to files and modules.** Pinned by `TestCardPythonSeeds`.
9. **Python test-file classification in the row, read by the landing fixer cap across hubs** (a misread lets a fixer edit tests past the cap). Pinned by the `IsTestFile` and `IsAnyTestFile` rows in langtable_test.go:107-121.
10. **The `keepWorkingTreeText` refactor, including the removal of a deleted file.** Pinned by the existing dotnet row `AChangedTestProjectFileTheWorkingTreeDeletedIsRemovedFromTheCheckout` (redfirstdotnet_test.go:243).
11. **The python `--card` wiring (`derivePythonScope` → `pythonScope` card branch → `assignShare`) and its fallback to whole.** No gatecli test covers it. A break makes a card gate run whole, which is safe, or narrower, which the whole gates still catch. So it is not critical and no finding.
12. **The JUnit file a caller names stays after counting** (`invocationResults.finish`). No real-path test, because `runTiers` is stood in for. A break gives an unjudged exit 1, which fails safe, so it is not critical and no finding.

## Findings

- **LOW, design.** Location: `internal/gatecli/redfirstpython_test.go:45-116`. Summary: `TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun` duplicates five verdict cases that the broad `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` already drives through `judgePythonRedFirst`:
  - `AFailedTestCaseNamingTheTestIsRed` ↔ `ATestThatFailsOnTheBaseExitsZeroNamingItByNodeID`
  - `ARunThatPassedIsGreen` ↔ `ATestThatPassesOnTheBaseExitsWithTheGreenCode`
  - `AFileWithNoTestCaseRanNone` ↔ `ARunThatRanNoTestCannotBeJudged`
  - `AMissingFileJudgedNone` ↔ `ARunThatWroteNoJUnitFileExitsOne`
  - `ACollectionErrorOfTheTestsFileMakesItsTestsRed` ↔ `ATestFileThatDoesNotImportOnTheBaseExitsZero`

  Evidence: redfirstpython_test.go:72-86 against 147-167. Fix: drop those five rows, or fold the rows the run test lacks into its table. The run test lacks the failure of another test, the parametrized class case and the other-module case. Keep a recording-reading row only if no existing tier0 test already runs `readJUnitResults` over every recording; `junit_test.go:72` appears to do so.

Tool calls:
1. Grepped gatecli's test files for a python scope or `--card` test and for the dotnet removal row, because the manifest did not show which gatecli tests cover the python scope path or the shared keep-and-remove helper.

No throwaway repositories were created.
