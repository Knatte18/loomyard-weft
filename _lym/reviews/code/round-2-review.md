---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "Commit 3cae73a rewrote all five recordings through TestPytestJUnitContract's -record-junit mode: each file's run path is the contract test's own TempDir (/tmp/lym-1000/rwlgr/TestPytestJUnitContract4240755965/002/), sources.txt has the exact line shape the record mode writes, and no later commit touches the files. TestReadJUnitResults' CollectionError row expects the recording's path and interpreter frames, and the row passes in a tier1 run of this tree."
  - id: F2
    status: open
    answer: The decision record has no added entry that settles it, so it stays held by the parent. A gate log shows the test passing (run 20261206T165349Z, 16.8s) after c79f57a and before the F3/F4 commit. The latest tier1 run, 20261206T170220Z, skipped it with uv is not on PATH.
  - id: F3
    status: resolved
    answer: "requireManagedPython now captures stderr, skips only when uv says No interpreter found and puts uv's stderr in the skip, and fails on any other error with the command and its stderr. uv 0.13.9 prints error: No interpreter found for Python >=3.99 in virtual environments or managed installations, which the match catches."
  - id: F4
    status: resolved
    answer: The gate closure now fails with the gate's output when an exit-1 call leaves no run record, before it indexes records. A call with any other exit reads the records for its message through rig.records, which returns nil for a missing run log directory, so that path reports instead of panicking too.
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/gatecli/farmpython_integration_linux_test.go:213
    summary: "TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns has not run green in its committed form. It passed in gate run 20261206T165349Z before commit b7a043c changed it, and the last tier1 run, 20261206T170220Z, skipped it because uv was not on the tier's PATH. The change description's Verification section still says the test has not run since c79f57a."
    fix: "Leave the test as it is and defer this finding to the run's parent, who chooses one of two options. (a) Allow one more foreground run, `lym gate test --tier 1 ./internal/gatecli -- -run TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, from an environment whose PATH holds uv, so the final form is seen green. (b) Accept the test as landed: it passed at 20261206T165349Z, and b7a043c changed only its skip and its no-record failure paths. Under either option, rewrite the summary's Verification bullet in _lym/landing/summary.md to cite the passing run and to say that a run without uv on PATH skips the test."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/gatecli/junit_test.go:54
    summary: "No tier0 test reads the recording class-parametrized.xml. TestReadJUnitResults has rows only for the four older recordings, and the only other readers, TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase and TestPytestJUnitContract, are tier1. PATTERN-test-stand-ins requires the reader to run over every recording in a tier0 test."
    fix: "In TestReadJUnitResults (internal/gatecli/junit_test.go), add a row after CollectionError named ClassParametrized, path testdata/junit/class-parametrized.xml, wantCounts tierCounts{discovered: 3, passed: 2, failed: 1}, and one wanted failure. Its test is \"tests.test_halves.TestHalves.test_halves_evenly[3]\": readJUnitResults names a case `<classname>.<name>`, junit.go:98. Its lines are the non-empty lines of the failure's message and text: \"assert (3 % 2) == 0\", \"self = <test_halves.TestHalves object at 0x7b48edfaab70>, value = 3\", \"@pytest.mark.parametrize(\\\"value\\\", [2, 3])\", \"def test_halves_evenly(self, value):\", \">       assert value % 2 == 0\", \"E       assert (3 % 2) == 0\", \"app/tests/test_halves.py:7: AssertionError\". Unverified: that nonEmptyLines trims leading whitespace the way the CollectionError row's \"return _bootstrap...\" line suggests, and that failureKeptLines keeps all seven lines. Take both from the first failing run of the new row, and keep the recording unedited."
---

### [MEDIUM] The Python farm round-trip test has not run green in its committed form

**Location:** `internal/gatecli/farmpython_integration_linux_test.go:213`
**Issue:** This carries round 1's F2, which is held by the parent; the decision record has no added entry that settles it.
The gate logs add evidence. The test passed in run `20261206T165349Z` (16.8s), on the form commit `c79f57a` left.
Commit `b7a043c` later changed only `requireManagedPython` and the gate closure's no-record check.
Tier1 run `20261206T170220Z`, the last one, skipped the test with `uv is not on PATH`.
So the shipped form has never run, and the gate that ran on this tree did not exercise it.
The change description's Verification section is stale: it says the test has not run since `c79f57a` and that the last run failed on the command comparison.

### [BLOCKING] class-parametrized.xml has no tier0 reader test

**Location:** `internal/gatecli/junit_test.go:54`
**Issue:** PATTERN-test-stand-ins, under "Something outside the repository", says the production code that reads the outside thing runs over every recording in a `tier0` test.
`TestReadJUnitResults` (tier0) holds rows for `passed.xml`, `failed.xml`, `collection-error.xml` and `no-tests.xml` only.
`TestRunTierReadsTheJUnitFile` (tier0) copies the same four.
The recording this diff adds, which commit `3cae73a` recorded again, is read only by tier1 tests: the red-first call test's two new rows and `TestPytestJUnitContract`.
On a machine without pytest for `python3` the contract test skips, as it did in this round's run.
A drift in how `readJUnitResults` names a class method's parametrized case would then surface only in tier1, through a call test that does not show the node name the reader produced.
This round's tier0+tier1 run of `TestReadJUnitResults`, `TestPytestJUnitContract`, `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` and `TestRunTierReadsTheJUnitFile` passed, with the contract test skipped.

## Focus departures

None. Verdicts on the three focus entries:

- JUnit recordings: every recording matches `sources.txt` and the record mode's output shape, and the paths inside the XML are the contract test's own TempDir. No hand edits remain, and `junit_test.go`'s CollectionError expectation matches the recording it reads. The new finding F2 sits in this focus area.
- `requireManagedPython`: the skip names the missing prerequisite and how to install it, and it includes uv's stderr. Any other failure reports the command and uv's stderr. Not a defect.
- The gate closure: an exit-1 call with no run record fails with the gate's printed output, so it no longer panics. Not a defect.
