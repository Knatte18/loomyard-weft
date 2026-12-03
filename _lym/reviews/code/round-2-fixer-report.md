---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/gatecli/farmdotnet_integration_linux_test.go` gains the tier2 test `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`.
  It sets `syscall.Umask(0o077)` after the fixture's restore and before `startFarm`, restores the umask in `t.Cleanup`, and is not parallel because the umask belongs to the process.
  It runs the fixture's tier on the farm and asserts the record's host is the farm, with both tests passed and none failed.
  The rig setup moved into `newDotnetFarmRig`, which the tier1 test `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and the new test share.
  Commits 2a97f39ed and 035e61070 (the second adds the `//lym:only upkeep` marker, the doc comment and a header line, after the self-check).
- Not red-checked: `dotnet` is not on PATH here, so the gate ran the test and it skipped; `go vet ./internal/gatecli` is clean.
  The fork lenses also showed the test cannot fail on the fault: `lymfarm` sets `NonRoot` whenever `-test-root` is given, so a test farm runs commands as the test's own uid.
  The test's doc comment says so. A farm with a separate run user would be needed to show the fault, and no test kit provides one.

## Self-check

- fix-code-correctness, MEDIUM: the new test passes with the defect in place; fixed by stating the limit in its doc comment, as no test farm has a separate run user.
- fix-code-correctness, LOW: the comment above the test is not a doc comment; fixed.
- fix-consistency, MEDIUM: the test lacked the `//lym:only upkeep` marker; fixed.
- fix-consistency, LOW: the file header did not mention the new test; fixed.
- fix-consistency, LOW: the doc comment did not start with the test name; fixed.
- fix-proposal, MEDIUM: the same as the first fix-code-correctness finding; merged with it.
- fix-proposal, LOW: the same as the doc-comment finding; merged.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
