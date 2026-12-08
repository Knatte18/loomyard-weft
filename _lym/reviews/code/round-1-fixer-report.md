---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1, fixed as proposed: commit `56d888455` (`gatecli: fix F1 — record the loosened farm-host checks of the .NET farm tests`) is a new empty commit, with nothing amended.
  Its last paragraph has one `Loosened-Check:` trailer for each of `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`.
  Each trailer names the widened farm-host check on the verdict record, which the local rerun now meets after a farm attempt with `RunnerCrash` set.
  Each gives the measured cause: `Internal CLR error. (0x80131506)`, exit 134 SIGABRT, in `20261208T073853Z-tier1-2469690.log`, and the same crash off the farm in `20261207T152959Z-tier1-1154424.log`.
  Before committing, I checked that both logs hold `0x80131506` and that both test names match their declarations.
  The commit changes no file, so no gate run or red-check applied.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
