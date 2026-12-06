```yaml
lens: fix-proposal
outcome: reported
```

**Proposals checked:** F1, F2, F3, F4, F7, F8, F9, F10 (fixed as proposed), plus F6 (the blast-radius edit). F5 is a parent decision and F6's edit is a one-word change, so I built no case against them.

**[MEDIUM] F4: a skipped changed test counts as having run**
- Changed text: `internal/gatecli/junit.go`, where `readJUnitResults` appends `testCase.node()` to `results.nodes` before the failure/skipped/passed switch. `judgePythonRedFirst` then takes any matching node as ran.
- Case: two changed tests, `test_a` and `test_b`. A tier's file holds `test_a` passed and `test_b` skipped (for example `skipif`, or a skip that only fires on the base). Nothing is red and the exit is 0, so both count as ran. The call reports "every changed test passed on the base" and exits `RedFirstGreenExit`.
- Evidence: `testdata/junit/passed.xml` holds `test_skipped` with a `<skipped>` element, and `nodes` includes it.
- Impact: a skip is no evidence the test passes on the base, so this is the same false green that F4 set out to close. The proposal took "every test case" literally.

**[LOW] F3: the tier0 rows still stand in for fabric**
- Changed text: `TestPythonRedFirstCallRun_ExitsBeforeAnyTierRunsWhenItCannotRunTheTests` in `redfirstpython_test.go`. It sets `baseTree: memoryTree{...}` and an `exportBase` closure that always errors.
- Case: F3's premise is that the tests must not stand in for `fabricengine`, and its proposal keeps the no-git rows in tier0. Carrying that out leaves a `memoryTree` in place of the commit read, and a closure in place of the export, in three rows. The same pattern F3 called forbidden is still there.
- Evidence: the `AnExportOfTheBaseThatFailsExitsOneWithoutRunningATier` row exists only through the closure. A real fabric cannot fail the export while the commit read succeeds, since an invalid rev fails the earlier `ChangedTests` read.
- Impact: the proposal contradicts itself. The two rows that don't reach the export, "no test changed" and "no JUnit tier", can run against a real fabric in tier1 at one hub each. Only the export-failure row has no real counterpart.

**[LOW] F10: the "ran none of the tests" clause covers one of two new unjudged cases**
- Changed text: `docs/overview.md`, the clause "a Python run that ran none of the tests".
- Case: after F4, a changed test that no tier ran exits `RedFirstUnjudgedExit` even while another test passed. "Ran none of the tests" reads as every test, so it omits this exit. A reader would not expect an unjudged exit on a partly run set.
- Evidence: `redfirstpython.go` `no tier's run ran …` branch.
- The `--card` claim in the overview is correct. `DeriveCards` starts from `seed.File` and `seed.Module` (`derive.go:72-97`).

**No findings for F1, F2, F7, F8, F9, F6**
- F2: `VenvDirName` and `ConftestName` are constants, so the package-level `toolOutputDirs` initialises fine.
- F8: pytest exit 5 is read as 0 by the tier, so the "exited N" branch fires only for real failures.
- F9: header tokens are prepended only for collected tests, whose enclosing blocks are all classes. The decorator and class-line change is the intended effect.

**Calls made (2)**
1. `grep DeriveCards` in `internal/pythonimpact/derive.go`: to check F10's `--card` claim, since my context held only the first 60 lines of that file.
2. A second read in the same call of `git`-side state was not needed, so I stopped there.

I created no throwaway repositories.
