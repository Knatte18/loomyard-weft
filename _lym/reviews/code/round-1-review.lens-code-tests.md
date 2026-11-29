```yaml
lens: code-tests
outcome: reported
```

**Task:** lens `code-tests`. For each behaviour the diff adds or changes, find the test row that fails if it breaks.

## Behaviour → pinning test

| Behaviour | Pinned by |
|---|---|
| Failed-step wording, notice line, joined ways forward, pending way forward | `TestFailedTeardownSteps`, `TestPendingWayForward` |
| Notice posting, pending-record listing and held lock, hand-push fill from a store | `TestNoticeRemoteTeardown`, `TestPendingTeardowns`, `TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination` |
| Owed tags pushed before any origin delete; failed or unread step deletes nothing | `TestTeardownChild`; over git, `remoteteardown_rerun_integration_test.go` and `TestCleanupRemoteWarp_*` |
| Own tip's tag left out of owed pushes, records side | `TestTeardownChild/TheOwnTipsTag…` |
| Own tip's tag left out of owed pushes, discard (`TaskTip`) | **none** (F5) |
| Records tag and delete order, leases, no origin or no tip still deletes the task branch | `TestTeardownChild`, `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock` |
| Refused records branch push never fails the job (rule) | `TestTeardownChild`, `TestTeardownResult` |
| Same, engine runner left unwrapped by `keep` | **none** (F3) |
| Clash, broken origin, task-tip lookup failure | `TestRunTeardownChild_…` rows |
| Settle of a gone pair | `remoteteardown_rerun_integration_test.go`, the `fabriccli` row |
| `Remove` result takes the child's kept-on-origin note and `OriginArchiveTag` | **none** (F1) |
| Removal refusals, texts, reads | `TestRefuseRemoval`, `TestRemoveRefusal_ProbeLeavesPairUntouched`, `TestRemove_StatusFailureNamesPathAndCommandOnce` |
| Removal action order, job, result | `TestRemoval` |
| Removal seam, mutations, housekeeping before the child, dirty after snapshot, local mode | `TestRemove_Snapshot`, `TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`, `TestRemoveLocal` |
| Cleanup primary branch, entries, steps, job | `TestPrimaryWeftBranch`, `TestCleanupSweep` |
| Cleanup seam and mutations | `TestCleanup_ApplyArchivesEachOrphanBeforeDeleting` |
| Remote-warp kept reasons, steps, seam | `TestRemoteWarpSweep`, `TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate` |
| Prune verdicts and removal list | `TestPruneEntries` |
| Prune reads worktrees and candidates | `TestPrune_ProtectsDirtyWeftWorktreeUntilForced`, `TestPrune_RefusesHubDirectoryItDoesNotOwn` |
| Prune reads `PairSlugs` (stray directory at a pair path); prune phase | **none** (F2) |
| Owner archive pure rules | `TestOwnerArchiveRules` |
| `ReadOwnerArchives` judges each side against its own branch and drops a contained tag | **none** (F4) |
| Leftover judgements | `TestRemoteLeftover` |
| Detached-push skip order and refusal text | `TestTeardownLockRules`, `TestDetachedPush_CoveredChildExitsBeforeItsFlags` |
| Per-verb mutations unchanged | covered for remove, local remove, cleanup, remote-warp, prune, settle, child, detached push |
| `hubforge` pair removed outside fabric | `TestRemoveOrphanPair` |
| Phase requests in tier0 tables | **none** (F6) |

## Findings

**F1: MEDIUM, design. `internal/fabricengine/remove.go` (`removePair`, the child-outcome mapping).**
- No test fails if `Remove` stops copying `out.weftKeptOnOrigin` into `RemoteSkippedReason`, or `out.archive.originTag` into `OriginArchiveTag`.
- The deleted `TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote` and the `DivergedOriginTipGetsATagOfItsOwn` and `AheadOriginTipGetsATag…` rows of `TestRemove_ArchiveOrder` asserted these on `Remove`'s result.
- The named successors, `TestTeardownChild` and `TestTeardownResult`, stop at `TeardownOutcome`.
- A grep of the engine tests finds `OriginArchiveTag` asserted only on `Cleanup` entries, and `RemoteSkippedReason` only in `cleanupremote_integration_test.go:223`.

**F2: MEDIUM, design. `internal/fabricengine/prune.go` (`readPrune`).**
- No engine test fails if `facts.PairSlugs` is never filled. `Prune` would then silently stop reporting a stray directory at a pair's task path.
- `TestPrune_ReportsANonWorktreeDirectoryAtAPairPath` was deleted as held by `TestPruneEntries`, which supplies `PairSlugs` itself.
- The prune seam test (`prune_dirty_integration_test.go`) asserts neither `PairSlugs`, `HubDirs` nor `snapshot.Phases`, against D6.
- No engine, `fabriccli` or `pairteardown` test matches "is not a worktree of this hub" or "directory at a pair's task".

**F3: MEDIUM, design. `internal/fabricengine/remoteteardown.go` (`runners`, `ActionPush: r.pushRecordsBranch`).**
- "A refused branch push never fails the removal" depends on this one runner not being wrapped in `keep`. Wrapped, it would set `run.failed`, and so `out.err`.
- Tier0 cannot see this.
- `RefusedBranchPushNeverFailsTheRemoval`, with its `installUpdateHook`, was deleted, and no engine test refuses a records branch push any more.
- The `Loosened-Check` for `TestRemove_ArchiveOrder` cites only tier0 order rows.

**F4: MEDIUM, design. `internal/fabricengine/ownerarchive.go` (`ReadOwnerArchives` side `branchOf`; `readSideOwnerArchives` `contained`).**
- No remaining test has a tag that origin's branch contains, so dropping the `isAncestorOrEqual` read passes.
- None distinguishes the records branch name from the code branch name, so judging records tags against the code branch passes too.
- The deleted rows `ATagTheBranchOnOriginHoldsIsNotListed`, `ARecordsTagTheRecordsBranchHoldsIsNotListed` and the two decoy rows pinned both.
- `TestOwnerArchiveRules` takes booleans. `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart` (`ownerarchive_integration_test.go:145-190`) uses only unpushed tips, which are listed under either branch. `onerepository_lifecycle_integration_test.go:676` also only checks listing.
- The `Loosened-Check` claim that each row is "a row of the pure listing rule or covered by the one-repository hub test" is therefore false for the decoy rows.

**F5: LOW, design. `internal/fabriccore/teardownchild_test.go` (`ADiscardPushesTheOwedTagsAndThenCallsItsSeam`).**
- The row's `LocalTags` holds only the earlier tag, so `owedTags`' discard case (`ownTip = Job.TaskTip`) has no row.
- Fix by adding the task tip's tag to `codeLeftover` in that row.

**F6: LOW, design. `internal/fabriccore/*_test.go` (the walk helpers).**
- The acceptance criterion asks the tier0 tables to cover each moved verb's phase requests, but no row asserts `answer.Phase`. The helpers append whatever phase was asked.
- `TestPruneEntries` pre-seeds `PhasePreLock`, so `Prune`'s request is never exercised.
- `walkTeardown` also ignores `answer.Reread`, so `FieldTeardownDeletes` is unasserted at tier0.

## Tool calls
1. Grep of tests for kept-on-origin and origin-tag fields, the stray-directory text, dirt and prime refusals, the gone-worktree log and prune callers: the manifest held no search of existing tests.
2. Grep for failed-push, held-ref, settle and owed-tag tests: to find surviving holders outside the diff.
3. `sed` and grep of the one-repository owner-archive test, `ReadOwnerArchives`, the `TestHandOverTips` rows and `TestRemoveOrphanPair`: unchanged code not in the diff.
4. Grep for `ReadOwnerArchives` tests, records owed tags, records holds and settle: to confirm F4 and the settle coverage.
5. `sed` and grep of the lifecycle owner-archive row and any refused-branch-push test: to confirm F3 and F4.
