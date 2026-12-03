```yaml
lens: code-tests
outcome: reported
```

## code-tests lens report

**Critical behaviours and the tests that pin them**

1. **Slug fix.** A remote removal of a pair on `knut/&lt;slug&gt;`, with the slug's own branches only on origin, keeps the colleague's branch on origin and deletes the slug's own code and records branches there. Pinned by `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/AfterACheckoutOfAColleaguesBranchNamedAfterTheSlugWithTheOwnBranchesOnlyOnOrigin` (`internal/fabricengine/broadflows_test.go:228`, asserts at :257-272). The rule-level row is `TestRemoval/ABranchOwnBySuffixBesideOwnBranchesOnlyOnOriginKeepsThatBranchOnOrigin` (`internal/fabriccore/removal_test.go:345`).
2. **Slug fix, refusal side.** A remote removal of a pair that is its own by suffix alone asks origin for the slug's own names. A failed read refuses before any mutation, and a local removal asks origin nothing. Pinned by three `TestRefuseRemoval` rows (`internal/fabriccore/removal_test.go:157-163`).
3. **A gone pair's pending teardown record is settled, with the teardown lock as its one mutation.** Pinned by `TestCommand_RemoveScenario/RemoveRemoteSettlesThePendingRecordOfAGonePair` (`internal/fabriccli/removelanding_integration_test.go:526`). This is the old test moved, with no assertion lost.
4. **`push` with the teardown lock held pushes nothing.** Pinned by `TestCommand_PushStatusAndSyncStatusFlow/PushSkippedWhileTeardownLockHeld` (`internal/fabriccli/pushsyncstatus_integration_test.go:335`). Moved, with no assertion lost.
5. **The handed-over pair's local removal ends its session and leaves its origin branches standing.** Pinned by `TestRun_TeardownScenario/HandedOverPairIsRemovedLocallyEndingItsSessionAndLeavingOriginBranches` (`internal/pairteardown/teardown_integration_test.go:457`). It stays at tier 2, as before, with no assertion lost.
6. **A cancelled run's record is deleted and its removal committed; a running record stays.** Pinned by the `TestRemovalSeams/RemoveCancelledRecord_*` rows (`internal/pairteardown/removalseams_integration_test.go:44-77`).
7. **An orphan or bench pair whose archive tag push is refused stays standing, untagged.**
   - Orphan: `TestRemoveOrphanPair/ARefusedArchiveTagPushLeavesThePairStanding` (`leftover_integration_test.go:199`). It now uses `refuseCodePushesNaming(t, h, "")`, whose case pattern `**` refuses every ref (`leftover_integration_test.go:125`), so it is equivalent to the old blanket hook.
   - Bench: `TestRemoveBenchPairs/ARefusedArchiveTagPushKeepsTheBenchPair` (`leftover_integration_test.go:454`).
8. **A bench pair's live process is ended, not refused.** Pinned by `TestRemoveBenchPairs/LiveAndBoardNamedPairsAreEndedOrKeptAndTheRestArchivedAndRemoved`. The dropped row with no lock held is covered because `holdRunLockFromLiveProcess` itself calls `registerLiveProcess` (`leftover_integration_test.go:113`), so the same registered process is ended.
9. **A taken-over run's commits never reach origin and the run is handed over after an owed archive pass.** Pinned by `TestPushRun_HandsOverOnATakeover/AFailedArchiveOwesThePassAndTheNextPushNamingTheRunHandsItOver` (`handover_integration_test.go:699`). That second push now asserts `ErrHandedOver`, the mark and the origin transitions. No test now drives an unnamed push after an owed pass; that is a single corner, so no finding.
10. **The origin code tip read gives the machine of the newest transition.** Pinned by `TestInstallRequiredSeams`'s `requireCodeTip("oslo")` and `requireCodeTip("bergen")` (`requiredseams_integration_test.go:643-667`). `commitStatus` commits, pushes and fetches (`requiredseams_integration_test.go:119-131`), so it reaches origin as the old `CommitOnBare` did.
11. **The off-branch row no longer leaves the shared prime on `side`.** `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` checks out `branch` again after committing (`anchorqueue_integration_test.go`, the `if tt.offBranch { checkout branch }` after the commits). The no-upstream and pruned-ref rows restore what they change in cleanups.

**Findings**

- **LOW · consistency · `internal/fabriccli/cli_test.go:382`** — `TestCommand_CloneWithoutIntoUsesTheResolvedCwd` is a new top-level test function, split out of the old `TestCommand_CloneDestination` table. It is a narrow test that `TestCommand_CloneAndReconcileOverAClonedHub` could hold as one more step running its own clone without `--into`. Evidence: `cli_test.go:382-409` (piece 002, lines 382-409).

No other finding. Every critical behaviour the diff adds, fixes or moves has a test that would fail if it broke.

**Tool calls**
1. `sed`/`grep` over `anchorqueue_integration_test.go` 60–140, `leftover_integration_test.go` 85–131 and `requiredseams_integration_test.go` `commitStatus`. My context lacked three things: whether the off-branch row checks the prime out again, whether `holdRunLockFromLiveProcess` registers the process and how `refuseCodePushesNaming` handles an empty part, and whether `commitStatus` pushes to origin.

I created no throwaway repositories.
