---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The fixer's deferral stands on the evidence: in this round's three-run call the crash hit the first farm run of TheFarmGetsWhatItLacksOnceAndPassesBothTests, not the second, so it is not tied to any state the cut leaves between the two runs. The test still fails one run in three, so the finding stays open at MEDIUM, for the run's parent to choose."
  - id: F2
    status: resolved
    answer: "The record check now wants Command equal to \"dotnet test '\" + farmDotnetTestProject + \"'\", RunDir equal to filepath.Join(rig.prime, farmDotnetDir) and Discovered equal to 2, all built from the test's own constants and the rig's paths, never from values the gate rendered."
  - id: F3
    status: resolved
    answer: "runAttemptRows holds the row \"a pytest tier that writes no JUnit file is no verdict\" again: a gateslot.CounterPytest tier with gateslot.ResultsJUnit runs `true` and wants noVerdict(\"no JUnit XML file of at most 32 MiB\")."
  - id: F4
    status: resolved
    answer: The change description opens with a per-test table of test wall, subtest run times and setup with wait, with the command that produced it.
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmdotnet_integration_linux_test.go:304
    summary: TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks still fails one run in three; a farm run of TheFarmGetsWhatItLacksOnceAndPassesBothTests crashes the CLR (0x80131506, exit 134) and runs again on this machine
    fix: "site not found — the crash lies outside the test, and two choices close the finding. Either accept the test as it is until the investigation the change description names (board note farm-dotnet-clr-crash) lands, and say in the change description's Design decisions that the crash can hit the first farm run as well as the second, as this round's call showed; or find the cause in the farm server or the .NET runtime it runs and remove it there in this run. Whether the crash happens at the review base is unverified: no run of the base's test was read, and the writer's 3-of-6 figure for the base flow comes from a tree no commit keeps. Either way, confirm with lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=3 -v."
  - id: F5
    severity: BLOCKING
    class: scope
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:28
    summary: "The after times in the study, its index entry and the change description were measured at fe0fd7b34, but the fix round then changed the measured tests: aab582d56 put a live farm row back in runAttemptRows and eb6d1f29c changed the .NET farm test, so the figures are not from the final commit the task asks for, and the description's claim that the commit after fe0fd7b34 changes docs alone is false"
    fix: "On HEAD, run lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -count=1 -v twice and the same with --tier 2 twice, and read each call's wall time from its tier line. Replace the after figures (37.3 and 34.7 s at tier1, 57.3 and 35.0 s at tier2) with them in three places: report.md lines 28-29 of the preamble's outcome, the test-time-remeasure-2026-12-06 entry's Outcome line in docs/research/README.md, and the Times table of _lym/landing/summary.md, whose After column header names the measured commit. Rewrite or drop the note about the 57.3 s call to match what the new calls show, keeping a note for any call whose .NET farm run crashed and ran again on this machine. In summary.md, delete the sentence \"The figures come from fe0fd7b34; the commit after it changes docs alone.\" or replace it with the commit the new figures come from. The before figures stay."
---

### [MEDIUM] The .NET farm test still crashes the CLR one run in three

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go:304`

**Issue:**
I ran `lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=3 -v` on HEAD.
Runs one and three passed.
Run two failed: the first farm run of `TheFarmGetsWhatItLacksOnceAndPassesBothTests` printed `Fatal error. Internal CLR error. (0x80131506) Aborted`, the gate called it a runner crash (exit 134, SIGABRT) and ran tier0 again on this machine,
so the test's checks at lines 304 and 307 saw a local record with no sent packages.
No change in the range removes the crash or hides it: the test still asserts the farm host and the sent packages, and the failure shows.
The crash hit the first farm run this time, before anything the cut changed between the two runs could matter,
which supports the fixer's deferral that the cause lies in the farm or the .NET runtime.
The change description says only the second farm run crashed; this call shows the first can too.
Lowered from BLOCKING to MEDIUM, as the evidence points outside the diff and the choice between accepting the flake and investigating it here is the parent's.

### [BLOCKING] The after times were measured before the fix round changed the measured tests

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:28`

**Issue:**
The task asks to measure on the final commit, two calls per tier, and give both in the change description.
The change description's Times table, the study's preamble and its index entry give after figures from fe0fd7b34.
After that commit, eb6d1f29c changed the .NET farm test's checks and aab582d56 put back the live row "a pytest tier that writes no JUnit file is no verdict" in `runAttemptRows`, which runs one more tier on the shared live farm in every tier1 and tier2 call of the package.
The case the figures were measured on has changed, and the change description's sentence "The figures come from fe0fd7b34; the commit after it changes docs alone." is false: `git log --stat fe0fd7b34..HEAD` shows two commits that change `internal/gatecli` test files.

## Rejected

- Focus item 2: the record check in `TheFarmGetsWhatItLacksOnceAndPassesBothTests` compares Command, RunDir and Discovered against values the test builds from `farmDotnetTestProject`, `farmDotnetDir` and `rig.prime`, not values the code under test rendered; no defect.
- Focus item 3: the restored `runAttemptRows` row reaches the `ResultsFile` and `ResultsWhole` mapping in `runFarmAttempt` with a JUnit pytest tier that writes no file and wants no verdict; no defect.
- The dropped live rows for a farm refusal and for low free space: their decision is held by `TestAttemptEndOf`'s rows, the refusal text by `internal/gaterun`'s attempt test and the low-free-space flag by `internal/farmserve`'s run session test, and the task asks to move such decisions into farmcore tier0 rows; no finding.
- The removed local .NET run: `TestGateTest_DotnetFixture` still runs the fixture's vstest tier on this machine; no finding.
- The umask 077 test's server start through `/bin/sh -c 'umask 077 && exec "$0" "$@"'`: the shell execs the server in its place, so the pid and the ambient capabilities `lymbin.StartFarm` grants carry over, and the farm is still started only through `lymbin.StartFarm`; no finding.
