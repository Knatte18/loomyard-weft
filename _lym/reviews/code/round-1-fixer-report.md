---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Commits `bba64066c` (F1, F2) and `febec1063` (self-check).

### F1

The read of an assets file's `targets` no longer names a dependency on a referenced project.
The package ranges under project-type target libraries are still read.
Premise confirmed in `lym-csharp`'s `LymCsharp.Regression.Tests/obj/project.assets.json`,
where project entries list other projects as bare versions.
The self-check changed the fix as proposed in one respect: the referenced projects are collected per target,
from each target entry's own `type`, instead of from `libraries` for the whole file.

### F2

The `targets` ranges are read only when no `packages.lock.json` lies beside the project that holds the `obj` directory.
The doc comments, `internal/farmlisten/doc.go` and the change description say so.
`lym loom validate-description` passes.

The fact the finding names as unverified, that a restore from a valid lock file never fetches an eclipsed lower bound,
is still not shown by a run in this round:

- `internal/gatecli/farmdotnet_integration_linux_test.go` encodes it: `farmDotnetPackages` holds `microsoft.testplatform.objectmodel@17.14.1` and no 17.12.0,
  and `TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun` expects a farm restore with no reachable feed to pass on exactly those, sent from lock files alone.
- `lym gate test --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixture -v` failed here before any farm restore:
  the rig's farm took no run because it "could not install libicu-dev: apt-get update exited 100: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)".
  Its first subtest then ran into the 5 minute command timeout.
  This was not run at the merge base.
  Log: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261204T091016Z-tier1-3204125.log`.
- A read of NuGet.Client's restore sources did not settle it either way.
- The change description's sentence that the fixture test passed is the author's, and this round saw no passing run of it.

If the fact is false, a lock-file project behaves on the farm as it did before this change.

### Tests and red-checks

`lym gate test ./internal/farmlisten` passes (tier0).
Each check below ran `TestWorktreeDependencies` in tier0 with the covered code broken or not yet written:

- `DotnetReadsLockAndAssetsFilesAndSkipsBinAndTestdata`, project skip disabled: failed, naming `Other.Lib@1.0.0`.
  Checked against both versions of the skip.
- `DotnetAProjectWithALockFileBesideItIsNamedByIt`, lock-file condition disabled: failed, naming `Unlocked.Bound@1.0.0`.
- `DotnetReadsLockAndAssetsFilesAndSkipsBinAndTestdata`, new `net9.0` target run before the per-target change: failed, lacking `Other.Lib@0.9.0`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `Targets` field comment stale about project dependencies: fixed.
- fix-consistency, LOW, `WorktreeDependencies` doc comment dropped "package": fixed.
- fix-proposal, LOW, one id that is a project in one target and a package in another lost its package ranges: fixed.
- fix-affected-set, LOW, `WorktreeDependencies` doc comment dropped "package": fixed (duplicate of the fix-consistency one).
- fix-affected-set, LOW, `Targets` field comment stale: fixed (duplicate of the fix-consistency one).

## Disputed

## Deferred

## Rulings
