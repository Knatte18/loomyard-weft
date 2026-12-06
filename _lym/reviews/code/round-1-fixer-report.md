---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The review kept the no-git rows in a tier0 test. Those rows would keep a memoryTree and an export closure, the stand-in F3 forbids, so every row now runs in the tier1 test over the real fabric. The export-failure row names a commit the repository lacks, so the real export fails."
  - id: F4
    disposition: fixed-differently
    reason: "The review asked for every test case read to count as a run. A skipped case is no run of the test, so a skipped changed test would still read as green; junitResults.nodes holds the cases that were not skipped."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1, F3, F7: `internal/gatecli/redfirstpython_test.go` is deleted and its helpers live in `internal/gatecli/redfirstpython_integration_test.go`.
  `junitXML` and `junitCase` are gone.
  The tier-run stand-in copies a recording under `testdata/junit` unchanged into `request.junitFile`.
  The one tier1 test builds a hubforge hub, commits the base, leaves the diff in the working tree, and sets `exportBase` and `baseTree` to the real `fabricengine` export and `commitTree`, as production does.
  `TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun` is deleted, and its failure-of-another-test case is the row `AFailureOfAnotherTestThanTheChangedOneJudgedNone`.
  Its parametrized-class and other-module rows are dropped, which F5 covers.
- F2: `pythonimpact.ConftestName` is exported and `pythonimpact.VenvDirName` is declared, used by `toolOutputDirs`.
  `gatecli` uses both and drops `venvDirName` and `conftestFileName`.
- F4: `junitResults.nodes` lists the cases of a file that were not skipped.
  `judgePythonRedFirst` returns the changed tests a case names in `pythonVerdict.ran`.
  `pythonRedFirstCall.run` exits `RedFirstUnjudgedExit` naming each changed test no tier ran when none is red.
  Rows: `AChangedTestThatNoTierRanCannotBeJudged` and `AChangedTestThatASkipEndedIsNoRunOfIt`.
- F6: `_lym/landing/summary.md` names `langtable` as the blast radius; `lym loom validate-description` accepts it.
- F8: the no-test reason names the exit code when it is not 0.
  Row: `ARunThatExitedWithAnErrorBeforeAnyTestRanNamesItsExit`.
- F9: `testDefinitions` keeps each class's decorators and definition line, and prepends those of every enclosing class to a test's tokens.
  Row: `AChangedClassDecoratorChangesEveryTestOfTheClass`.
- F10: `docs/overview.md` describes the python checkout run and the `--card` scope.
  The unjudged cases read the same in `docs/overview.md`, the long help of `redfirst.go` and `internal/gatecli/doc.go`.

Commits: `74bdbcb83` (F1, F2, F3, F4, F7, F8), `104c6101c` (F9), `36382a637` (F10), `1473fa2bd` (self-check follow-ups to F3, F4, F10).

Red-checks, each through `lym gate test` with the test shown to run:
- `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase/AChangedTestThatNoTierRanCannotBeJudged` failed with the unran check off (`len(unran) > 100`): exit 3, the green refusal.
- `.../ARunThatExitedWithAnErrorBeforeAnyTestRanNamesItsExit` failed with the exit-code branch off: the output named "ran none of them".
- `TestChangedTests/AChangedClassDecoratorChangesEveryTestOfTheClass` failed with the class headers left out: no test changed.
- `.../AChangedTestThatASkipEndedIsNoRunOfIt` failed with the skipped guard off: exit 3, the green refusal.
Each break was restored, and `git diff` was empty after the last restore.

## Self-check

- fix-code-correctness, LOW: a skipped changed test counts as having run. Fixed differently with F4: `nodes` leaves out skipped cases.
- fix-code-correctness, LOW: the `exportBase` field doc says a test replaces it. Fixed: the second doc line is gone.
- fix-consistency, LOW: `internal/gatecli/doc.go` lacks the unran-test exit. Fixed.
- fix-consistency, LOW: the long help of `redfirst.go` says "whose tier runs ran none of the tests". Fixed.
- fix-consistency, LOW: `docs/overview.md` says "ran none of the tests". Fixed.
- fix-proposal, MEDIUM: a skipped changed test counts as having run. Fixed, same as the first line.
- fix-proposal, LOW: the tier0 rows still stand in for fabric. Fixed: every row is in the tier1 test over the real fabric.
- fix-proposal, LOW: F10's clause covers one of two unjudged cases. Fixed, same as the third line.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

F5 is a `decision`-class finding that went to the parent; it is neither fixed nor reported here.

## Rulings

None reached this round.
