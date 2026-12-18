---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F1 and F3 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

- **F2** (`recordsfamily_beam_test.go`): the subtest no longer writes the account-free beam.yaml before `MarkBeam`, and the comment line about an uncommitted removal is gone.
  Red-checked: `MarkBeamDropsTheAccountsTheBeamForkedWith` with the `dropForkedAccounts` call removed from `pawlwiring.go` fails on both `OwnAccountFile` assertions.
  The call is restored and `git diff` of `pawlwiring.go` is empty.
- **F4** (`recordsfamily_pairhub_test.go`, `recordsfamily_helpers_test.go`, `builderbudget_test.go`):
  - Restored `ArchiveRenameCommitsAdditionAndDeletion` after the merged round-record step, and `RecordsCherryPickInProgressCommitsTheTransition` after `MidMergeSkipsWithoutTouchingTheMerge`.
    The cherry-pick step inlines the status check as `headChangedFiles()` against `filepath.ToSlash(statusRel)`.
    Restored its helpers `startStoppedCherryPickInRecords` and `runGitAllowingFailure`.
  - Measured the records family at tier1 (`-run 'TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_'`):
    717 git calls with both steps restored, over the bar of 700.
    Per D10 the family drops steps of its own: `CommitRecordsCommitsALateDriveReport` (707 after) and `TransitionCommitsTheTrackedWritesAndNamesItsCodeTipAndItsRun` (697 after).
    Removed the helper `commitInTaskWorktree` and the `bytes` import, both unused after the drops.
  - `builderCallCap` is 230, the count the scan finds.
  - Updated the change description's hub-tests line, builder cap, records figure (697) and To check by hand items.
    `lym loom validate-description` is ok.
  - Red-checked: with `fabricengine.MergeStateActive` forced true, the restored cherry-pick step fails ("want a transition commit") and the archive-rename step fails (its added and deleted assertions).
    The line is restored and `git diff` of `internal/fabricengine` is empty.
  - The commit carries two `Loosened-Check` trailers for the two dropped steps.
- **F5** (`pusher_integration_test.go`): added `t.Parallel()` after `tiergate.Require`, and dropped "serially" from the file header.
- **F6** (`parkwait.go`, `start.go`): `pauseBeforeRetry`'s doc reads as the review proposed, split over two lines; `start.go` loses " (seedAndCommitBootstrap)".
- **F7** (`recordsfamily_serial_test.go`): the doc line reads "Wire runs every row of the table, and wireLightweight runs only its first."
  The `rows` field comment two screens below said "recipe rows" too; it now says "table rows" (found by the self-check).

`lym gate test --guards ./internal/loomcli` passes.
`lym loom lint-comments --base 8e23250` is ok.

## Self-check

- fix-code-correctness: no report findings ("no findings").
- fix-code-consistency, LOW: the `rows` field comment at `recordsfamily_serial_test.go:308` kept "recipe rows" — fixed.
- fix-proposal, MEDIUM: the change description's claim that other packages pin the dropped trailer step — fixed; it now says no `loomcli` test drives that commit.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached me this round.
