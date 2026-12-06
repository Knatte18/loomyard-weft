---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/doc.go:706
    summary: internal/gatecli/doc.go is 1010 lines, past PATTERN-file-length's 1000-line cap, and the ratchet in cmd/lym/filelength_test.go does not list it; the base held 987 lines, this task's python red-first paragraph took it to 1009, and this round's unran-test sentence at line 706 to 1010
    fix: "Bring internal/gatecli/doc.go from 1010 lines to 1000 or fewer, checked with wc -l, without adding a ratchet entry. The python red-first paragraph, lines 690-709 (20 lines), repeats facts the doc comments of pythonRedFirstCall.run, isTestSide and linkVirtualEnvironments in internal/gatecli/redfirstpython.go already state, and it fits in 10 lines. Replace lines 690-709 with these 10 lines, each under 120 characters of text: (1) `Under the python scoper the changed tests are the test functions `pythonimpact.ChangedTests` names.` (2) `The verb writes the base's tree into a temp checkout through fabric.` (3) `Every changed test-side file, `conftest.py` files included, keeps its working-tree text there.` (4) `The `.venv` of the worktree root and of each tier's `dir` is linked into the checkout through `fslink`.` (5) `It runs once each tier of the key that holds `{targets}` and sets `results: junit`, with the checkout as its root.` (6) keep line 699 as it is. (7) `The verdict reads each tier run's own JUnit file, kept outside the checkout, whatever the tier's exit code.` (8) `A test is red when a failed or errored test case names it, or a collection error names its file.` (9) `Bound: a package the virtual environment installs in editable mode reads the worktree's sources,` (10) `unless pytest puts the checkout's first on the import path, as its `pythonpath` setting or a flat layout does.` The three unjudged-exit lines 704-706 are dropped from the paragraph; carry their one case the exit-code list lacks into its bullet at line 718, rewritten on the same single line as `or when a C# change's tests cannot be selected or run, or a Python change's cannot be run or one ran in no tier.` That nets 1010 - 20 + 10 = 1000. Each line here is a candidate I read in the file and checked against the code it describes; the fixer may word them otherwise as long as the file ends at 1000 lines or fewer and each fact stays true."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/gatecli/redfirstpython.go#junitNamesTest
    summary: No recording pins junitNamesTest on a test in a Test class, a parametrized case or a same-named test of another module, since the recordings under internal/gatecli/testdata/junit hold only module-level tests run from the test file's own directory, and a session cannot record one while lym sessions refuse python
    fix: "Two choices for the run's parent. Accept the gap: junitNamesTest's class, parametrized-id and other-module matching stay untested. Or build what is missing: the parent or the operator sets shuttle.deny_python to false for the hub, and a session records with a real pytest run a JUnit file of a failed parametrized method of a Test class under an inner rootdir. The session adds it under internal/gatecli/testdata/junit with its source line in sources.txt, and a row of TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase in internal/gatecli/redfirstpython_integration_test.go names it in its recordings map, which pythonTierRuns.run copies unchanged into request.junitFile."
prior:
  - id: F1
    status: resolved
    answer: pythonTierRuns.run copies the recording a row names from testdata/junit byte for byte into request.junitFile; junitXML and junitCase are gone, and no row writes XML of its own.
  - id: F2
    status: resolved
    answer: pythonimpact declares VenvDirName (derive.go) and ConftestName (narrow.go) once; redfirstpython.go and the long help in redfirst.go use them, and no other non-test file of gatecli or pythonimpact spells either literal.
  - id: F3
    status: resolved
    answer: The call test builds a hubforge hub, commits the base, drives fabric.ExportCodeTreeAt and commitTree over the real fabric, and stands in only runTiers. It spawns git, so tier1 is the lowest tier that fits. I accept the fixer's choice to keep every row there, since a tier0 row would need the stand-in F3 forbids. The test passes at tier1.
  - id: F4
    status: resolved
    answer: run collects the tests each green tier ran and exits RedFirstUnjudgedExit naming every changed test no tier ran. The rows AChangedTestThatNoTierRanCannotBeJudged and AChangedTestThatASkipEndedIsNoRunOfIt pin it. Counting a skipped case as no run is stricter than the fix asked, and right.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: The Merge danger section names langtable, which covers the changed shipped python row.
  - id: F7
    status: resolved
    answer: TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun is gone, and its other-test-failure case is the call test's row AFailureOfAnotherTestThanTheChangedOneJudgedNone.
  - id: F8
    status: resolved
    answer: A tier run with no test case and a non-zero exit is reported as exited <code> before any test ran. runTest returns the tier's judged pytest exit, so the code named is pytest's own when its JUnit file was read. The row ARunThatExitedWithAnErrorBeforeAnyTestRanNamesItsExit pins it.
  - id: F9
    status: resolved
    answer: Each class block keeps its decorators and class line as its header, and a test's tokens open with the headers of its enclosing classes. The row AChangedClassDecoratorChangesEveryTestOfTheClass pins it.
  - id: F10
    status: resolved
    answer: docs/overview.md's red-first paragraph now describes the python checkout run and its unjudged cases, and its scoper line names the --card scope that starts from the cards' Python files and modules.
---

### [BLOCKING] internal/gatecli/doc.go passes the 1000-line cap

**Location:** `internal/gatecli/doc.go:706`

**Issue:** PATTERN-file-length caps a production Go file under `internal/` at 1000 lines, and no file joins the ratchet.
`internal/gatecli/doc.go` held 987 lines at the merge base and holds 1010 now; it is not in the ratchet in `cmd/lym/filelength_test.go`.
The guard there carries `//lym:only parent-align finalize`, so no task gate catches this, and the landing would fail on it.
Most of the python red-first paragraph restates the doc comments in `redfirstpython.go`, and its three unjudged-exit lines repeat the exit-code list below it.
So the paragraph can shrink to half its length and lose no fact.

### [MEDIUM] junitNamesTest's class, parametrized and other-module matching has no recording

**Location:** `internal/gatecli/redfirstpython.go#junitNamesTest`

**Issue:** Carried from round 1's F5, which the run's parent holds; the decision record has no added entry that settles it.
The recordings hold only module-level tests whose classname is the bare file stem.
So no test pins how `junitNamesTest` matches a `Test*` class member, a parametrized id or a same-named test of another module.

## Focus answers

- Every JUnit file the call test hands to the code is a byte-for-byte copy of a recording under `testdata/junit`.
- The call test drives the real fabric export and commit read over a hubforge hub, stands in only for the tier runner, and sits at tier1, the lowest tier for a test that spawns git.
  It passes: `lym gate test --tier 1 ./internal/gatecli -- -run TestPythonRedFirstCallRun` ran 14 tests (the test and its 13 rows), 14 passed.
- `.venv` and `conftest.py` are each declared once, in `pythonimpact`, and used everywhere else.
- A changed test that no tier ran, while another test passes, exits `RedFirstUnjudgedExit`, not the green exit.
  Red tests still win, which is right.
- The no-test reason names the exit code when it is non-zero, and that code is pytest's own once its JUnit file was read.
- A changed class-level decorator changes every test of the class.
- `docs/overview.md` describes the Python checkout run, its unjudged cases and the `--card` scope.
- The blast radius `langtable` covers the changed python row.

## Notes outside this round's scope

This round is incremental, and it raises a new finding only when it is BLOCKING and sits on a changed hunk, so the two notes below are not findings.
The parent may want them as board notes.

- Turning on the Python alphabet makes plan checks with C#-only branches reach Python plans, though those branches hold for every non-Go alphabet.
  `isInterfaceMethod` in `internal/planglyph/plangate.go` reads every non-C# method whose signature does not open with `func (` as a Go interface method.
  A Python method's signature, as quarry v0.5.0 reports it, opens with `def`.
  So a re-sign arrow on any Python method draws a BLOCKING `resign-interface-method` finding.
  `checkRenameNamespacePair` in `internal/planparser/validate.go` runs only under csharp.
  Yet under python a slash-free self glyph is a module with no disk path, so a module Rename pair such as `shapes.circle# -> shapes.disc#` reads as a file pair and is not refused.
  The change description's Bounds name only the planglyph rename and Create derivations.
- The decision record says red-first runs no shared build, as `red_first_shared_build: false` says.
  The red-first code does not read that field, as its doc comment admits.
  So a python tier that sets `shared_build` would still run the hub's build in the checkout.
