---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Code review round 1 — fixer report

`lym gate test --guards ./internal/fabriccore` passed on the last commit, with 1730 of 1730 tests and subtests in the package.
No production file changed, and no assertion was loosened.

## What changed

Each red check broke the named code, saw the named test fail, and restored the file from the commit.

- **F1** (`66f77bf2b`): the walks in `cleanup_test.go` and `remotewarp_test.go` fail on a read outside the lock or of another field.
  Red check: `PhasePreLock` in `CleanupOrphan`, and in the second read of `RemoteWarpDelete`, failed the rows of `TestCleanupSweep` and `TestRemoteWarpSweep` on the new message.
- **F7** (`413e42866`): `walkFlow` fails on a refusal and drops the phase of a failed read.
  Red check of the refusal: a refusal returned by `OwedTagPushes` failed `TestTeardownChild` with `the flow refused: broken`.
  The phase drop is **not red-checked**: no existing walk fails a read whose phase a rule then tests for, so no test changes its result without it.
- **F2** (`e8bd74c69`): rows `UnreadWiredNamesCommitNoAnchor` and `UnreadAnchorLayoutWiresNothing`.
  Red check: without the `NamesError` and `MarkerLayoutError` cases of `settleReconcileMarker`, both rows failed.
- **F2, from the self-check** (`e45b271cb`): rows `UnreadMoveRecordTouchesNothing`, `UnreadRecordedAnchorIsNeitherPushedNorWired` and `UnreadWiredNamesWireNothing`.
  Red check: without the `MoveError`, `MigratedError` and `WiredNamesError` stops, all three rows failed.
- **F3** (`97522a9a7`): stop row `InvalidShortname`.
  Red check: without the `ShortnameErr` return of `cloneShortnameStop`, `TestCloneFlow/StopInvalidShortname` failed.
- **F5** (`0ddbd1dc6`): row `UnresolvedTargetStops`.
  Red check: without the `TargetResolves` case of `JudgeJunction`, `TestJunctionRules/Junction` failed on that row.
- **F6** (`0089b88d7`): stop row `AdoptCodeCheckedOut`.
  Red check: without the loop over `codeEntries`, `TestAddFlow/Stops/AdoptCodeCheckedOut` failed.
- **F8**: `_lym/landing/summary.md` says the filter of hub-reserved names and the two unwire values are untested, names both checkout stops, and has the new figures.
  `lym loom validate-description` passes.
  The file is left uncommitted for the loop that owns `_lym`.

## Self-check

- `fix-code-correctness`: no findings. It notes that the phase drop of F7 has no red check, as stated above.
- `fix-proposal`: no findings.
- `fix-code-consistency`, LOW, other sweep stops lost their rows: fixed differently.
  `MoveError`, `WiredNamesError` and `MigratedError` got rows, since without their stops the sweep touches a pair that may be mid-move or wires from a failed read.
  `BranchError`, `RepoRootError` and `ScanError` got none: as read in `reconcile.go`, no record write depends on them alone.
- `fix-code-consistency` left two sets partly checked, and I did not check them further:
  lost stops of F3, F5 and F6 driven by a field not named `*Error` or `*Err`, and the takeover walk that `9dd1a2bb8` removed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
