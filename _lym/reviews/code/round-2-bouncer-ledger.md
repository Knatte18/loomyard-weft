---
round: 2
ledger:
    - key: dotnet-farm-second-run-clr-crash
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: dotnet-farm-record-dropped-command-rundir-discovered
      rounds:
        - 1
      status: resolved
    - key: farmattempt-results-file-facts-untested
      rounds:
        - 1
      status: resolved
    - key: summary-lacks-per-test-setup-run-figures
      rounds:
        - 1
      status: resolved
    - key: after-times-measured-before-fix-round
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
The CLR crash in `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` is the one key that carries over.
Round 1 saw it on the second farm run; round 2 saw it on the first, in one of three runs.
The review places the cause in the farm server or the .NET runtime and lowered it to MEDIUM,
leaving the choice between accepting it and investigating it to the run's parent.

Round 1's coverage and change-description keys are resolved.

Round 2 opens one key: the after times in the study, its index entry and the change description predate
the round 1 fixes to the measured tests, and the description says the later commit changes docs alone.
