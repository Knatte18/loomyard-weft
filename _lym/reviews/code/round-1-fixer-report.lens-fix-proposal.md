```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals that were applied as written. Four findings, none blocking.

1. **MEDIUM**: `internal/fabricengine/prune_dirty_integration_test.go`, the F1 merge of `TestPrune_RefusesHubDirectoryItDoesNotOwn` (with F5's stray directory).
   - **Summary:** the merged test is looser than the test it replaced, and its doc comment says otherwise.
   - **Evidence:** `requireUnowned` is called on `dry.Entries` and `forced.Entries` only, never on `applied.Entries`. The new comment says "Every run reports both Unowned".
   - **Also dropped:** the deleted test asserted `entry.Error` contains "not a linked worktree". `requireUnowned` checks only `Unowned` and `Removed`, and no trailer records the loss.
   - **Fix:** call `requireUnowned("apply", applied.Entries)`, and assert the error text for the `notes-weft` entry.

2. **MEDIUM**: `internal/fabricengine/cleanup_primary_integration_test.go`, deletion of the `TwoRepository` row (F1), against F8's trailers in commit `7d4e68fee`.
   - **Summary:** the F8 trailer names a holder that this same commit narrowed so it no longer holds the assertion.
   - **Evidence:** the trailer says `TestCleanup_PrimaryBranchSurvivesForceWhenNotCheckedOut` is held by "the after-checkout test". The base test ran on a two-repository hub (`hubforge.CopyHub`), and the after-checkout test is now one-repository only.
   - **Gap:** no engine test now runs `cleanup --apply --force` on a two-repository hub whose prime has left the default branch. That branch of `readPrimaryWeftFacts` reads the board branch precisely so that this case is safe. `TestPrimaryWeftBranch` takes `BoardBranch` as a made-up fact. The apply test keeps prime and board both on `main`, so reading the wrong one passes it.
   - **Fix:** restore the row. It guards an irreversible delete.

3. **LOW**: `internal/fabricengine/pendingteardown.go`, the new settle reader (F9).
   - **Summary:** it returns plain errors from `inspectPair` and `originPairBranch`.
   - **Evidence:** `executor.go` documents `snapshotRead` as "A read that fails for a field returns a *fieldReadError, or several of them joined."
   - **Behaviour:** it is correct today, because `runRule` returns a plain error as it stands and the transport chain survives. Only the stated contract disagrees.

4. **LOW**: `internal/fabriccore/removal_test.go`, `walkRemoval` (sibling of F3).
   - **Summary:** the comment and the `firstTip` parameter still model a records tip read before the commit.
   - **Evidence:** "The first read finds firstTip as the records tip". After F3, `readUnderLock` reads no tip.

Checked and not a finding: deleting `TestRemove_NoOriginSkipsArchiveAndCompletes` leaves the reader's no-records-origin path covered by the `RemoveNoOriginUnderRemoteExitsZero` step in `internal/fabriccli/cleanupremove_integration_test.go`.

Tool calls, and why my context lacked each:
1. Grep for tests of a removal with no records origin: no search for them was in context.
2. Grep of `internal/fabriccli/fabric.go` around the settle caller, to see whether the changed result shape matters there: the file was never read.
3. Read of `internal/fabriccli/cleanupremove_integration_test.go`: it was never read.
4. Grep of that file for the no-origin removal step: the previous read stopped before it.
