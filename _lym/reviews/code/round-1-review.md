---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/farmdotnet_integration_linux_test.go:292
    summary: TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks now fails most runs, its second farm run crashing the CLR (exit 134) and running again on this machine
    fix: "site not found — find why the second farm run of subtest TheFarmGetsWhatItLacksOnceAndPassesBothTests crashes the CLR (Internal CLR error. (0x80131506)) and remove that cause, so the test passes every run. The diff changed two things ahead of that run: it dropped the local gate run before the farm starts, and the second rig.restore(t) at the top of this subtest. As a first candidate, put rig.restore(t) back as the subtest's first statement, ahead of the obj removal loop, as the base had it. It is unverified that this ends the crash, since the base was not run here. Confirm with lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=3 -v, which must pass all three. If the crash proves to be in the farm or the .NET runtime, not the test, fix it there or keep the test's base flow, rather than ship a test that fails most runs."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/farmdotnet_integration_linux_test.go:309
    summary: the farm runs' record is no longer checked for its Command, RunDir and Discovered, a loosened check that no Loosened-Check trailer names
    fix: "In TheFarmGetsWhatItLacksOnceAndPassesBothTests, extend the record check at line 309 to also want record.Discovered == 2 and record.Command and record.RunDir equal to literal values, taken from the run log of a passing farm run of this test (the gate prints its path on the tier's computed line). The literal values are unverified; read them from such a log, never from the code that renders them. It is unverified that the widened check fails once the farm runs a different command or directory. Otherwise, add a commit whose message carries a Loosened-Check: trailer that names these three dropped fields and a measured cause, such as the time the removed local run took from a gate log of this branch."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmattempt.go:627
    summary: no test now catches a break in how runFarmAttempt hands ResultsFile and ResultsWhole to farmcore, so a farm JUnit tier with no whole results file could pass on its exit code alone
    fix: "Add one row to runAttemptRows in internal/gatecli/farmattempt_integration_linux_test.go, or to a cheaper test that drives runFarmAttempt over the fake lease in farmroute_integration_linux_test.go if that lease can finish a pytest JUnit tier, that sets the tier to gateslot.CounterPytest with gateslot.ResultsJUnit, runs a command that writes no JUnit file, and wants noVerdict(\"no JUnit XML file of at most 32 MiB\"). The removed row did exactly this; restore it if no cheaper driver exists. Whether the fake lease can drive a JUnit tier is unverified."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:1
    summary: the Goal's first point, where the farm tests spend their time per test, rig setup against the run, shows no figures in the change description
    fix: "In the change description's opening section, add the per-test figures the cut was chosen from: for each farm integration test of internal/gatecli, its rig setup time and its run time, taken from a -v gate log of this branch, with the log's command. If no such log is kept, take one with lym gate test --wait --no-carry --host local --tier 2 ./internal/gatecli -- -count=1 -v."
---

### [BLOCKING] The .NET farm test now fails most runs

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go:292`

**Issue:** I ran `lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run 'TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks' -count=3 -v` on this branch, and the tier failed.
In at least two of the three runs, subtest `TheFarmGetsWhatItLacksOnceAndPassesBothTests` failed at line 304: `run 2 went to ""; want the farm`.
The gate printed `Internal CLR error. (0x80131506)`, `Aborted`, and `tier0 crashed its test runner on the farm (exit 134, SIGABRT)`, then ran the tier again on this machine.
The change description reports the same crash in one of the two tier2 calls it timed, and in the umask farm during development, and files it as a board note.
The base's four timed calls show no such crash.
Ahead of the crashing run, the diff removed the local gate run and the second `restore`, so the diff is the most likely cause.
A test that fails most runs on this host is a defect the change ships, whatever its cause turns out to be.
`TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` makes a single farm run, so it does not reach the second run that crashes.

### [MEDIUM] The farm record lost its Command, RunDir and Discovered checks

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go:309`

**Issue:** At the base, each farm run's record had to match the local run's `Command`, `RunDir`, `Discovered`, `Passed`, `Failed` and `Failures`.
The diff keeps only `Outcome`, `Passed`, `Failed` and `Failures`, so a farm run with the wrong command, the wrong directory or a different discovered count now passes.
No other test in the diff's range checks those fields for a .NET farm run.
No commit in the range carries a `Loosened-Check:` trailer.
The Goal asks for cuts, but it does not name this comparison, so the rubric's loosened-check rule applies.

### [MEDIUM] gatecli's results-file facts have no test

**Location:** `internal/gatecli/farmattempt.go:627`

**Issue:** The diff removes the live row "a pytest tier that writes no JUnit file is no verdict", which was the only test that reached `ResultsFile: results != nil, ResultsWhole: resultsWhole`.
`TestAttemptEndOf` pins the decision once the facts arrive, not how gatecli derives them.
If that mapping broke, a JUnit tier whose results file never came back would be judged on its exit code and could pass.
That lands wrong code, so the gap counts as critical.
The other dropped rows hold no such risk.
The farm's own free-space flag is pinned in `internal/farmserve/runsession_integration_linux_test.go:522`.
The refusal mapping is still reached by the budget re-run fallback case in `farmroute_integration_linux_test.go`.

### [LOW] No per-test figures for where the farm tests spend their time

**Location:** `_lym/landing/summary.md:1`

**Issue:** The Goal's first work point asks where the farm integration tests spend their time, per test, rig setup against the run itself.
The change description explains in words why the .NET tests and the shared flows dominate, but it gives no per-test setup or run figure that the choice of cuts rests on.

## Rejected

- code-scope F1, fold the umask check back into the package test's farm: the two tests sit in different tiers (tier1 and tier2), so folding them moves tier2 work into every tier1 run. The package test's second farm run is also the run that crashes (F1 above), so a farm there is no sound host for the check until F1 is fixed.
- Measuring on fe0fd7b34 rather than the final commit: the only commit after it changes docs alone, as the change description says, so the figures hold for the final tree.
- The study's index entry and preamble name task branches such as `ts-gatecli-farm`: the study already names every earlier task this way, as the repository's own record of its work, so the rubric's rule on naming the tooling does not reach it.
- Behaviour of `farmcore.AttemptEndOf` against the old switch: every end and the order between them match the base code, as the code-correctness lens traced case by case. `TestAttemptEndOf` asserts literal ends and duplicates no other farmcore test.
