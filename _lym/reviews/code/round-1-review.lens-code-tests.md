```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour, I looked for the test that fails if it breaks, and for narrow tests the diff adds that one broad test could hold.

**Critical behaviour → test that pins it**

1. **A failed walk in a pair leaves the pair's tree as it was and keeps the failed file.** `TestEnsure_StaleWalk`, failed-walk step (`internal/hubreconcile/ensure_integration_test.go`, the `pairStatus` and `os.Stat(brokenFile)` checks after `err := hubreconcile.Ensure`). Pinned.
2. **An unreadable pair config (a directory where `loom.yaml` should be) leaves the tree as it was.** No tier-1 test reaches it any more. The pair restore that item 1 pins is the same restore through `failRestoringConfig` (`walk.go`). That shared path is held; only this one failing input is unreached. A single case, so no finding.
3. **A failed board write restores every board file, a removed overview and the reinterpretation's marker, and does not move the build stamp.** `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`: `configFilesOf` equal before and after, the three paths gone, the porcelain status equal, no stamp. Pinned.
4. **A stale heddle overview is restored to its prior content after a failed write.** The deleted row is gone, but the overview goes into the same `prior` map as the config files (`walk.go:266` `snapshotFile`; restore at `walk.go:686/724`). Restoring prior content is pinned through `slack.yaml` (10 → 600 → back to 10) and `beam.yaml` in item 3's check. Held.
5. **A failed run_settings carry rolls back and leaves no stamp; the next walk carries them.** `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` (the `EnsureFailingRunSettingsCarry` step). Pinned.
6. **A worktree that is mid-merge is left unwritten and no stamp is written.** `TestEnsure_SkipsAMidMergeWorktreeAndRetries`. It checks the local file of each worktree separately: a merge record on the pair and a `MERGE_HEAD` on the prime. Pinned for both markers. The pair `MERGE_HEAD` and prime merge-record combinations are no longer reached, which is a single case and no finding.
7. **Two concurrent walks land exactly one board commit.** `TestEnsure_SkipsAMidMergeWorktreeAndRetries` (`boardBefore+1`). Pinned.
8. **An unwired pair stays unwritten: no path appears where the junction was, and no records commit.** `TestEnsure_WalksPairsThatComeAndGo` (the `Lstat` and `commitCount` checks). Pinned as strongly as before. The old test also walked a fresh stale hub whose pair gets no records commit, so sharing the walk loosens nothing.
9. **A prime that cannot take the move keeps both beam files, makes no commit and stages nothing.** `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`. Pinned.
10. **A moved beam setting stays in the board until the prime's upstream holds it.** `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime`. Pinned. With no upstream, the drop and the stamp are pinned by item 3's test, final walk.
11. **A failed board write keeps the moved value in both files, with no second move commit.** `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` (`primeCommits+1` checked twice). Pinned.
12. **An unpushed hub-wide commit is replayed over an upstream that moved on other paths; over a conflicting upstream it lands nothing and writes no stamp.** `TestEnsure_UnpushedHubWideCommit`, both subtests. Pinned.
13. **An unreachable board remote leads to no board write, no carry and no stamp.** `TestEnsure_WithoutANotifierOrAWorkingSeam`, first walk. Pinned.
14. **The reinterpretation's marker is committed exactly once after a failed walk, and a marked board is never rewritten again.** `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` (`fixtureHead..HEAD` marker commits == 1) and `TestEnsure_StaleWalk`, second walk (`slack.yaml` left at 10). Pinned.
15. **A walk keeps keys a newer binary wrote, and a repo-only machine file is never touched.** `TestEnsure_StaleWalk` (the `fabric.yaml` and `logger.yaml` checks, `machineFile`, and the pair commit holding `beam.yaml` alone). Pinned.

**Findings**

- **LOW · design** · `internal/hubreconcile/errors_test.go`, `TestEnsureOrWarn_WarnsWithTheWayForward`. It is a narrow tier-0 test whose fixture duplicates `TestEnsure_HeldLockTimesOutWithoutStamping` (`internal/hubreconcile/stamp_test.go`): a held lock on two temp dirs and `LockWait` of 50 ms. The warning check could be an assertion in that test. That test is parallel, but `logcapture` is process-wide, so the merged test would have to drop `t.Parallel`, or capture logs only in its own non-parallel test. Evidence: `errors_test.go`, the `TestEnsureOrWarn_WarnsWithTheWayForward` body; `stamp_test.go`, the `TestEnsure_HeldLockTimesOutWithoutStamping` body.

Apart from that finding, the diff leaves no critical behaviour unpinned. In `errors_test.go`, the `TestWorktreeError_NamesTheFileAndTheWayForward` rows assert literal expected strings, so they are not tautological.

I created no throwaway repositories.

Tool calls:
- `grep` in `internal/hubreconcile/walk.go` for `Overview` and `prior[`: my context lacked whether the overview is snapshotted into the same restore map as the config files.
