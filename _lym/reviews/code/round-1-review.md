---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/redfirstpython_test.go#junitXML
    summary: The new tests hand-write pytest's JUnit XML through junitXML and junitCase, a stand-in for an outside program's output that PATTERN-test-stand-ins forbids
    fix: "In internal/gatecli/redfirstpython_test.go, delete junitXML and junitCase. Make every JUnit file a test hands the code a copy of one of the recordings under internal/gatecli/testdata/junit (failed.xml, passed.xml, collection-error.xml, no-tests.xml), picked by the row and copied unchanged into request.junitFile by the runTiers stand-in. Rename the call test's fixture test file and functions so they match a recording's test cases: failed.xml fails test_failing::test_breaks and passes test_failing::test_holds, and passed.xml passes test_passing::test_adds, so a fixture file app/tests/test_failing.py whose head adds test_breaks is red under failed.xml. junitNamesTest matches the classname test_failing as a dotted suffix of app.tests.test_failing. Each row keeps its intent: red on failed.xml, green on passed.xml with a fixture file test_passing.py, collection error on collection-error.xml, no test on no-tests.xml, and tier1 red in the two-tier row. A row whose case no recording holds, such as the parametrized class case and the other-module case, is dropped here; F5 covers its coverage."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/redfirstpython.go:29
    summary: venvDirName and conftestFileName repeat names pythonimpact already declares (the \".venv\" of toolOutputDirs and conftestName), against PATTERN-code-conventions' one named constant
    fix: "In internal/pythonimpact/narrow.go:24, rename conftestName to the exported ConftestName and update its use at narrow.go:140. In internal/pythonimpact/derive.go, declare an exported `const VenvDirName = \".venv\"` with a doc comment and use it in toolOutputDirs in place of the \".venv\" literal (derive.go:21). In internal/gatecli/redfirstpython.go, delete venvDirName and conftestFileName and use pythonimpact.VenvDirName and pythonimpact.ConftestName at every use: linkVirtualEnvironments, isTestSide and the long help in internal/gatecli/redfirst.go that concatenates venvDirName. gatecli already imports pythonimpact."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/redfirstpython_test.go#TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase
    summary: The new call test stands in for fabricengine, another module of the repository, through exportBase, which writes the base's files by hand, and through baseTree, a memoryTree in place of the commit read; PATTERN-test-stand-ins forbids adding such a stand-in
    fix: "Drive the real base export. Build the fixture as a hermetic git repository holding the base commit, with the working tree changed on top. Call pythonRedFirstCall with exportBase set to the real fabric export, fabricengine's ExportCodeTreeAt over that repository, and baseTree set to commitTree over the same fabric, as runPythonCheckoutRedFirst sets them. Keep runTiers stood in, since production fills it from gatecli's own runTest. The test then spawns git, so move it to tier1 (tiergate.Require(t, 1)) in a file of tier1 tests, and keep the rows that need no git, such as the key with no junit tier, in a tier0 test. Unverified: that a gitkit helper builds such a repository and that fabricengine.Open accepts a lymcwd.Location over it outside a hub. I did not read gitkit or fabricengine.Open. If neither holds, the fixer names what is missing in its report."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstpython.go#judgePythonRedFirst
    summary: A green verdict never checks that each changed test ran, so a changed test every tier deselects while another passes reads as passing on the base and the call exits RedFirstGreenExit
    fix: "In internal/gatecli/junit.go, add to junitResults a list of the node, testCase.node(), of every test case readJUnitResults reads, filled in its loop. In internal/gatecli/redfirstpython.go, have judgePythonRedFirst also return in pythonVerdict the tests a case names, matched with junitNamesTest. In pythonRedFirstCall.run, collect the tests that ran across the tiers. When none is red and a changed test ran in no tier, return redFirstCannotJudge naming those tests' node ids, in place of the green exit. Add a row to the call test for a tier whose recording names one changed test and not the other, taken from passed.xml, as F1 requires."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gatecli/redfirstpython.go#junitNamesTest
    summary: Once F1 drops the hand-written XML, no recording pins junitNamesTest on a class test, a parametrized case or a same-named test of another module, and a session cannot record one, since lym sessions refuse python
    fix: "Two choices for the run's parent. Accept the gap: junitNamesTest's class, parametrized-id and other-module matching stay untested. Or build what is missing: the parent or the operator sets shuttle.deny_python to false for the hub, and a session records with a real pytest run a JUnit file of a failed parametrized method of a Test class under an inner rootdir. The session adds it under internal/gatecli/testdata/junit with its source line in sources.txt, and a row of the call test reads it."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:66
    summary: "The change description's blast radius names gatecli, though the diff also changes the shipped python row of the language table: its test_files feed IsAnyTestFile, so the landing fixer cap of every hub, and its glyph alphabet and plan kind turn on the plan checks of every python plan in planparser"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to `**Blast radius:** langtable`."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/redfirstpython_test.go#TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun
    summary: Five rows of the verdict test duplicate rows of TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase, which drives judgePythonRedFirst through run, and readJUnitResults over every recording is already pinned by junit_test.go
    fix: "Delete TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun from internal/gatecli/redfirstpython_test.go. Fold its one unique case that a recording holds, a failure of another test judged none (failed.xml with only test_holds changed), into the call test's table as a row expecting exit 1. Its parametrized-class and other-module rows rest on hand-written XML, which F1 removes and F5 settles."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstpython.go#run
    summary: A tier run whose JUnit file holds no test case is reported as having run none of the tests even when pytest exited non-zero, such as exit 4 for a node id it did not find, so the reason hides the failure
    fix: "In pythonRedFirstCall.run's verdict.noTestRan case, append `the run of <tier> ran none of them` only when code is 0. Otherwise append `the run of <tier> exited <code> before any test ran`, as noTestRanReason in redfirstdotnet.go does."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pythonimpact/changedtests.go#testDefinitions
    summary: A decorator on a test class, such as a class-level pytest.mark.parametrize, is dropped at the class line, so changing it changes none of the class's tests and red-first exits with the no-test code
    fix: "In testDefinitions, give a class's openBlock the start of its decorators when any precede it (decorators >= 0), else the class line's start. Record for each class block the tokens from that start to the end of the class line. Prepend those tokens of every enclosing class, outermost first, to a test definition's tokens when its block closes, so sameTokens compares them. Add a row to TestChangedTests in which only a class decorator changes, expecting each test of that class."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1164
    summary: "docs/overview.md is left stale: its red-first paragraph names only the Go overlay and the dotnet checkout and their unjudged cases, and line 1176 says the python scoper narrows only a computed or --base scope"
    fix: "In docs/overview.md, add a clause to the red-first paragraph (lines 1161-1165). It says that under the python scoper the changed pytest test functions run by node id in a checkout of the base, with the worktree's .venv linked in, judged from each tier run's JUnit file. Add the Python cases to the list of runs the check cannot judge: no tier that holds {targets} and sets results junit, and runs that ran none of the tests. At line 1176, change `narrows a computed or --base scope` to `narrows a computed, --base or --card scope`, and say that a --card scope starts from the cards' Python files and modules."
---

### [BLOCKING] Hand-written pytest JUnit XML in the red-first tests

**Location:** internal/gatecli/redfirstpython_test.go#junitXML

**Issue:** `junitXML` and `junitCase` build pytest's JUnit output by hand.
The tests feed it to `judgePythonRedFirst` and to the call test's tier runs: the `xml` rows of the verdict test and every `junit` entry of the call test.
pytest lies outside the repository, and PATTERN-test-stand-ins says what a stand-in for an outside thing answers is recorded from the real thing, never written by hand.
A test picks and cuts recordings and writes no new content into one.
The package already holds recordings under `testdata/junit` that the rows can pick from.

### [BLOCKING] Repeated names for `.venv` and `conftest.py`

**Location:** internal/gatecli/redfirstpython.go:29

**Issue:** `venvDirName = ".venv"` and `conftestFileName = "conftest.py"` declare a second time names `pythonimpact` already holds: the `".venv"` of `toolOutputDirs` at derive.go:21 and `conftestName` at narrow.go:24.
PATTERN-code-conventions asks for one named constant, declared once and referenced everywhere.

### [BLOCKING] The call test stands in for fabricengine's base export

**Location:** internal/gatecli/redfirstpython_test.go#TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase

**Issue:** In production, `exportBase` is `diff.fabric.ExportCodeTreeAt` and `baseTree` is a `commitTree` over fabric.
The test replaces both: a closure writes the base's files by hand, and a `memoryTree` stands in for the commit read.
That simulates `fabricengine`, a module of this repository.
PATTERN-test-stand-ins asks a test that crosses into another module to drive the real one, and says no change adds such a stand-in.
The dotnet call test's matching seam is older and not this diff's.

### [MEDIUM] Green without every changed test having run

**Location:** internal/gatecli/redfirstpython.go#judgePythonRedFirst

**Issue:** `judgePythonRedFirst` gives green when none is red, the exit is 0 and the file holds any test case.
`run` then sets `ran` for that tier.
Take a tier `pytest -m "not slow" {targets}` and two changed tests, one marked slow that fails on the base and one that passes.
The tier deselects the first and passes the second, and the call exits `RedFirstGreenExit` saying every changed test passed on the base.
The fix is then refused as showing no bug.

### [MEDIUM] No recording pins the class and parametrized node matching

**Location:** internal/gatecli/redfirstpython.go#junitNamesTest

**Issue:** `junitNamesTest` decides red over a dotted-suffix match that cuts a parametrized id.
A false match on another module's test would pass an unproven fix as red.
Its class, parametrized and other-module cases are pinned today only by hand-written XML, which F1 removes.
A recording needs a real pytest run, which these sessions refuse.
So the parent either accepts the gap or has a recording made.

### [MEDIUM] Blast radius narrower than the diff

**Location:** _lym/landing/summary.md:66

**Issue:** The diff changes the shipped python row.
Every hub's landing fixer cap reads that row's test-file patterns through `IsAnyTestFile` (`internal/loomcli/landingdeps.go:792`), and planparser reads its glyph alphabet and plan kind for every python plan.
A wrong row breaks more than `gatecli`.

### [LOW] Verdict test rows duplicate the call test

**Location:** internal/gatecli/redfirstpython_test.go#TestJudgePythonRedFirst_ReadsTheJUnitFileOfTheRun

**Issue:** The red, green, no-test, missing-file and collection-error rows each match a row of the call test, which reaches `judgePythonRedFirst` through `run`.
`junit_test.go` already reads every recording through `readJUnitResults`.

### [LOW] The no-test reason drops pytest's exit code

**Location:** internal/gatecli/redfirstpython.go#run

**Issue:** When the JUnit file holds no case, the reason is always that the tier ran none of the tests.
That holds even after exit 4, a node id pytest did not find, or exit 3, an internal error.
The dotnet path names the exit in `noTestRanReason`.

### [LOW] A test class's decorator is not part of its tests' definitions

**Location:** internal/pythonimpact/changedtests.go#testDefinitions

**Issue:** The `class` branch resets `decorators`, and a class block carries no tokens.
So a changed class-level `@pytest.mark.parametrize` changes no test, and red-first exits with the no-test code for that diff.

### [LOW] docs/overview.md left stale

**Location:** docs/overview.md:1164

**Issue:** The overview's red-first paragraph still describes only the Go and dotnet paths and their unjudged cases.
Its scoper line still says the python scoper narrows only a computed or `--base` scope.
The diff adds the Python checkout run and the `--card` derivation.

## Rejected

- The correctness lens's finding on a repository-root target such as `setup.py`: it reads as a module and falls back to whole. `planparser/doc.go` documents that a slash-free root file has no disk path there, and the fallback runs more tests, never fewer.
- No finding on scope: every change traces to a Goal point of the record or is forced by one, as the scope lens found.
  The tree-sitter-python indirect line in go.mod is forced by quarry v0.5.0.
