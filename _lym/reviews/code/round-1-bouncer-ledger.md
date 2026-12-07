---
round: 1
ledger:
  - key: dotnet-farm-second-run-clr-crash
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: dotnet-farm-record-dropped-command-rundir-discovered
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farmattempt-results-file-facts-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-lacks-per-test-setup-run-figures
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key opens here.

The BLOCKING key is the .NET farm test `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`:
its subtest `TheFarmGetsWhatItLacksOnceAndPassesBothTests` failed in at least two of three runs, its second farm run aborting the CLR (exit 134) and falling back to a local run.
The diff dropped the local gate run and the subtest's second `rig.restore(t)` ahead of that run; the cause is unconfirmed, so its fix is `design-wrong`.

Two MEDIUM keys are test coverage the diff removed:
the farm record's `Command`, `RunDir` and `Discovered` checks, with no `Loosened-Check:` trailer;
and the dropped live row that pinned a pytest JUnit tier with no results file as no verdict, the one test reaching `ResultsFile` and `ResultsWhole` in `runFarmAttempt`.

The LOW key asks the change description for per-test rig setup and run figures.
