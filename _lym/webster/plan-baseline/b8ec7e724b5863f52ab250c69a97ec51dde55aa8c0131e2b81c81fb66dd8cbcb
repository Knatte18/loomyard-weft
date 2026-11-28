# Card 3 — remove-rule

**Create:**
- `plan:internal/fabriccore#FieldPair` -> `const FieldPair Field = "pair"`
- `plan:internal/fabriccore#FieldRemoveDirtiness` -> `const FieldRemoveDirtiness Field = "remove_dirtiness"`
- `plan:internal/fabriccore#FieldPairOrigin` -> `const FieldPairOrigin Field = "pair_origin"`
- `plan:internal/fabriccore#FieldTaskBranchDelete` -> `const FieldTaskBranchDelete Field = "task_branch_delete"`
- `plan:internal/fabriccore#FieldRemovedPair` -> `const FieldRemovedPair Field = "removed_pair"`
- `plan:internal/fabriccore#SeamTeardownChild` -> `const SeamTeardownChild = "teardown_child"`
- `plan:internal/fabriccore#RemoveFacts` -> `type RemoveFacts struct`
- `plan:internal/fabriccore#PairFacts` -> `type PairFacts struct`
- `plan:internal/fabriccore#PairFacts.Remains` -> `func (p PairFacts) Remains() bool`
- `plan:internal/fabriccore#RemoveRefusalKind` -> `type RemoveRefusalKind string`
- `plan:internal/fabriccore#RemoveRefusal` -> `type RemoveRefusal struct`
- `plan:internal/fabriccore#RefuseRemoval` -> `func RefuseRemoval(snapshot Snapshot) (Answer, *RemoveRefusal)`
- `plan:internal/fabriccore#Removal` -> `func Removal(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#RemovalJob` -> `func RemovalJob(snapshot Snapshot) TeardownJob`
- `plan:internal/fabriccore#RemovalResult` -> `func RemovalResult(snapshot Snapshot) fabriclayout.RemoveResult`
- `plan:internal/fabriccore_test#TestRefuseRemoval` -> `func TestRefuseRemoval(t *testing.T)`
- `plan:internal/fabriccore_test#TestRemoval` -> `func TestRemoval(t *testing.T)`
- `plan:internal/fabricengine#RemoveSnapshotForTest` -> `func RemoveSnapshotForTest(t *Topology, l *lymcwd.Location, slug string, force, remote bool) (fabriccore.Snapshot, fabriclayout.RemoveResult, error)`
- `plan:internal/fabricengine_test#TestRemove_Snapshot` -> `func TestRemove_Snapshot(t *testing.T)`
- `plan:internal/fabricengine_test#TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot` -> `func TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot(t *testing.T)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Topology.removePair`
- `internal/fabricengine#Topology.refuseRemoval`
- `internal/fabricengine#Topology.refuseWhenNothingRemains`
- `internal/fabricengine#Topology.removeSibling`
- `internal/fabricengine#Topology.inspectPair`
- `internal/fabricengine#pairState`
- `internal/fabricengine#refusePrimeSlug`
- `internal/fabricengine#refuseDirtyWeftWorktree`
- `internal/fabricengine#deleteWarpBranch`
- `internal/fabricengine#TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal`
- `internal/fabricengine_test#TestRemoveRefusal_ProbeLeavesPairUntouched`
- `internal/fabricengine_test#TestRemove_ReturnsPairNotFoundWhenNothingRemains`
- `internal/fabricengine_test#TestRemove_StatusFailureNamesPathAndCommandOnce`
- `internal/fabricengine_test#TestRemoveLocal`
- `internal/fabricengine/doc.go`

**Delete:**
- `internal/fabricengine#pairState.branchPartRemains`
- `internal/fabricengine_test#TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk`
- `internal/fabricengine_test#TestRemove_DirtyRefusalLeavesPairIntact`
- `internal/fabricengine_test#TestRemove_WarpStatusProbeFailurePushesNoTag`
- `internal/fabricengine_test#TestRemove_PendingRecordsAreCommittedAndArchivedOnce`
- `internal/fabricengine_test#TestRemove_ForceStillArchives`
- `internal/fabricengine_test#TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#Topology.Remove`
- `internal/fabricengine#Topology.RemoveLocal`
- `internal/fabricengine#Topology.RemoveRefusal`
- `internal/fabricengine#commitPendingRecords`
- `internal/fabricengine#tagWeftTipForArchive`
- `internal/fabricengine#setAsideWeftTip`
- `internal/fabricengine#removeWarpWorktreeDir`
- `internal/fabricengine#Topology.holdTeardown`
- `internal/fabricengine#SetRemoveAfterLockHookForTest`
- `internal/fabricengine#validateWorktreeSlug`
- `internal/fabricengine#Topology.PairParts`
- `internal/fabricengine#Topology.SettleGonePairTeardown`
- `internal/fabricengine#Topology.RemoveStrayTaskPath`
- `internal/fabricengine#TestValidateWorktreeSlug`
- `internal/fabricengine_test#TestRemove_CommitsPendingRecordsIntoArchiveTag`
- `internal/fabricengine_test#TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation`
- `internal/fabricengine#SetTeardownChildReadHookForTest`
- `internal/fabricengine#SetHousekeepHookForTest`
- `internal/fabricengine_test#TestRemove_UnlandedWarpBranchIsKept`
- `internal/fabricengine_test#TestRemove_RemoteTrueDeletesWeftBranchOnRemote`
- `internal/gitkit#`

**Intent:** Move the rules of `Remove`, `RemoveLocal` and `RemoveRefusal` into `internal/fabriccore`'s new `removal.go`; `destroy.go` keeps every guard at execution and gains no rule (D4).

**Facts and phases (D2).** `Snapshot` gains `Remove RemoveFacts`: the slug, force, remote, local mode, the hub's prime name, the pair (`PairFacts`, today's `pairState`: task worktree registered, stray path, sibling worktree, both local branches, the warp branch read from the pair), the name origin holds the pair under, the merge probes' two answers, the task worktree's dirtiness, the sibling's dirty paths outside the record pathspec, and the under-lock facts (the recorded parent branch, the records hold, the record pathspec entries present in the sibling, whether the records store has an origin, the local records tip), the removed-pair facts, and the task-branch delete's kept result once reread.
The removed-pair facts are what is left after the two worktree removals:
whether the task worktree path was present right after its removal, whether the sibling worktree path is present, and whether the sibling branch exists.
`RemoveFacts` holds them apart from the pre-removal `PairFacts`.
`pairState` keeps its fields, and `inspectPair`, `refuseWhenNothingRemains` and `refusePrimeSlug` keep their signatures, returned errors and texts, so `Topology.PairParts`, `Topology.SettleGonePairTeardown` and `Topology.RemoveStrayTaskPath` stay unchanged.
The reader builds `PairFacts` from `pairState`, and `refuseWhenNothingRemains` asks `PairFacts.Remains`, the core's form of the deleted `branchPartRemains`, so the rule of what remains is stated once.
The pre-lock phase reads the pair and the merge probes (FieldPair).
`RefuseRemoval` asks for the origin read (FieldPairOrigin, today's `originPairBranch`) only when no worktree and no local branch of the pair remains, and for the dirtiness probes (FieldRemoveDirtiness) only once the merge refusals pass and force is unset, so a refusal reads no more than today's code and no path starts more git processes.
Slug validation stays `validateWorktreeSlug`'s, the slug rule `destroy.go`'s containment shares, run first as today; `TestValidateWorktreeSlug` holds the slug rule, and `TestRemove_Snapshot`'s reserved-slug row shows `Remove` runs it first.
A prime name that cannot be read refuses nothing, as today's `refusePrimeSlug`.
A `ReadFailure` of the origin read refuses the removal with the read's own error, as today's `refuseWhenNothingRemains` returns it, so an unreachable origin never reads as a pair origin lacks.

**Refusals.** `RemoveRefusal` carries a `RemoveRefusalKind` (prime, not found, origin unread, merge in progress, task dirty, sibling dirty) and today's text, the stray path's clause and the sibling's path list included.
The engine maps each kind to today's error: `ErrPairNotFound` wrapped, an error of the read's own text for origin unread, `*ErrMergeInProgress`, `siblingDirtyRefusal` unwrapping to `ErrPairSiblingDirty`, and the plain task-dirty error, so callers matching them with `errors.Is` or `errors.As` see no change (D5).
A gone task worktree skips the task-side dirtiness read, as today.

**Action list (D3).** Once the teardown lock is held, `Removal` answers, in today's order.
First an `ActionCommit` of the present record pathspec entries, the list ending there with a `Reread` of `FieldLocalRefs` for the records store, which reads the post-commit local records tip.
The next answer tags after the commit, as today.
In local mode it lists an `ActionTag` of the set-aside tag at that reread tip, which ignores the records hold, as `setAsideWeftTip` does.
Otherwise it lists an `ActionTag` of the archive tag (none with no origin, with today's skip reason) at that reread tip, or, when a records hold is held, at its held ceiling, which the reader reads through `heldCeiling` once the commit is done, as `tagWeftTipForArchive` reads it; `RemovalJob` puts the tagged tip in `WeftTip`.
Then an `ActionWorktreeRemove` of the task worktree, whose runner sweeps the pair's own junctions and its scratch link first and then runs `removeWarpWorktreeDir` and the leftover seam, as today; an `ActionWorktreeRemove` of the sibling with its local branch, through `removeWeftWorktree`; and an `ActionRefDelete` of the local task branch through `deleteWarpBranch`'s gate.
The list ends there with a `Reread` of `FieldRemovedPair` and `FieldTaskBranchDelete`, also when it ends on the failed sibling removal.
`FieldTaskBranchDelete`'s read copies the runner's kept result in process and starts no git process.
`FieldRemovedPair` reads only what `removeSibling` and `removePair` read after the teardown today, and never runs `inspectPair` or the merge probes:
the sibling worktree path's presence, `weftBranchExists` for the sibling branch, and the task worktree path's presence that the task worktree removal's runner keeps.
That runner reads the path right after `removeWarpWorktreeDir` and before the sibling removal, as today, so a path a late writer refills still counts as removed.
A failed sibling removal ends the removal with today's error only when the removed-pair facts show the sibling worktree path still present;
otherwise the next answer lists the task branch's delete with the same rereads, as today.
The task branch's delete never fails the list: its runner returns nil whatever `deleteWarpBranch` answers, a destructive refusal, a failed `BranchExists` or a failed delete included, and keeps its `(deleted, keptReason)`, which the reader fills into `RemoveFacts` on that reread; the next answer goes on to the seam call, as today.
Outside local mode it ends with an `ActionSeamCall` of `SeamTeardownChild`, whose runner hands `RemovalJob`'s job to the teardown hold after the local steps named below.
`RemovalJob` sets the verdicts today's code sets: `DeleteWeftOnOrigin` when remote is set and the removed-pair facts show no local records branch, `DeleteTaskOnOrigin` when remote is set.
`RemovalResult` builds `Finished`, `StrayPath`, the tags and `RemoteSkippedReason` as today, and the steps from the removed-pair facts:
the task worktree's step when the pair had a registered task worktree and its path was gone right after its removal, the sibling worktree's when the pair had one and its path is gone, the sibling branch's when the pair had one and it no longer exists, and the task branch's from the reread kept result; it copies `CodeBranchDeleted` and `CodeBranchKeptReason` from the reread kept result, never parsing `Outcome.Detail`.
The engine keeps what decides no rule, in the runners and on the exits it runs on today.
The task branch's `ActionRefDelete` runner first runs `removeAfterTeardownHook`, then the refill check of the task worktree's path when the pair had a registered task worktree, and then `deleteWarpBranch`.
The rule lists that action only when the sibling removal did not leave the sibling worktree on disk, so the hook and the refill check run on today's exits.
Outside local mode the `SeamTeardownChild` runner clears the pair's two failed-push records, runs `dropHeldRecordsRef` and then the housekeeping (`housekeepHook`, then `housekeepStores`), and only then hands the job to the teardown hold;
so all of them run while the teardown lock is held, by this call or by the child it started, before the hand-off, as today.
In local mode, which lists no seam call, the engine clears the failed-push records and runs `dropHeldRecordsRef` after a `runRule` that ended on no failed action, and runs no housekeeping, as today.
The workspace regeneration stays deferred to the verb's end, as today.
The refill check's `ErrStrayPathKept` ends no list: the task branch's runner returns nil on it too and keeps it in engine state as `strayErr`, which the engine returns after the job is handed, as today.
Every executed action records exactly the `Mutations` entries today's code records for it, kind for kind (D4).
When the list ends on a failed action, the verb returns that runner's own error: the archive tag's runner wraps `ErrArchiveFailed` as `tagWeftTipForArchive` does, and local mode's record commit keeps `commitRecordsPathsTry`'s `ErrPairBusy`, so callers matching them see no change (D5).

**Tests.** `internal/fabriccore`'s new `removal_test.go` is tier0, about 0.2 seconds added to one tier0 run.
- `TestRefuseRemoval`: each refusal and its text; force skips only the dirtiness reads; the origin read is asked only when nothing local remains; a failed origin read refuses with the origin-unread kind and its error's text; an unreadable prime name refuses nothing; a gone task worktree skips the task side.
- `TestRemoval`: the action order; a done commit whose reread tip differs from the first read, the tag's SHA and the job's `WeftTip` being the reread tip; local mode's set-aside tag and no seam call; no origin skips the archive with its reason; force still commits and tags; a kept task branch goes on, for a destructive refusal and for a failed branch lookup alike, still listing the seam call; a failed sibling removal with the sibling worktree gone goes on to the task branch's delete, and one with it still on disk ends the list; a task worktree path refilled after its removal still gives the task worktree's step, and a task worktree removed by hand gives none; a runner-kept refusal reason copied into `CodeBranchKeptReason` byte for byte; the job's verdicts; the result's steps and fields.

`TestRemove_Snapshot`, tier1, is the remove flow's seam test (D6): on a hubforge pair it asserts the phases read and their facts through `RemoveSnapshotForTest`, runs the verb, and asserts the end state and the exact `Mutations` entries of a removal (D4, D5).
On a pair holding an uncommitted record it asserts that origin's archive tag points at the post-commit tip and that exactly one archive tag exists on origin and locally, which the deleted `TestRemove_PendingRecordsAreCommittedAndArchivedOnce` asserted.
A row calls `Remove` on a reserved slug and asserts `errors.Is` of `ErrInvalidSlug` with the directory and its file still on disk.
One row sets a hook through `SetTeardownChildReadHookForTest` that tries the slug's teardown lock shared and records the answer: the in-process child reads its snapshot while the lock is held, at the child's point (D2).
The same row sets a hook through `SetHousekeepHookForTest` and asserts that it fires before the one set through `SetTeardownChildReadHookForTest`, which pins the housekeeping ahead of the hand-off.
`TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`, tier1: a hook set through `SetRemoveAfterLockHookForTest` writes an untracked file into the task worktree after the snapshot reads it clean; the worktree removal's `destroy.go` dirtiness check refuses at execution, and both worktrees stay (D4's acceptance criterion).
Kept engine tests guard what only git shows: `TestRemove_CommitsPendingRecordsIntoArchiveTag` (the trailer and the tag over real commits), `TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation` (the reader's pathspec exclusion), `TestRemove_UnlandedWarpBranchIsKept` (the gate at execution), `TestRemove_RemoteTrueDeletesWeftBranchOnRemote`.
`TestRemove_StatusFailureNamesPathAndCommandOnce` keeps the read error's text and gains a row whose task worktree's `.git` names a missing gitdir; it asserts the `check warp worktree status` text, no archive tag and the sibling worktree standing, which the deleted `TestRemove_WarpStatusProbeFailurePushesNoTag` held.
`TestRemoveLocal` keeps its rows; `CommitsRecordsAndTagsTheWeftTipWithNothingPushed` asserts the exact `Mutations` entries of a local removal, and `BusyLocksReturnErrPairBusyWithThePairIntact` keeps `errors.Is` of `ErrPairBusy` through the runner's error.
`TestRemoveRefusal_ProbeLeavesPairUntouched` keeps one refusal and its untouched-pair assertion; its per-kind rows are held by `TestRefuseRemoval`.
`TestRemove_ReturnsPairNotFoundWhenNothingRemains` keeps the origin read over a real origin and the row of a stray directory and its file surviving, which its `//testtiming:keep` reason names; `TestRefuseRemoval` holds its wording.
`TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal` follows the reader's new name for the sibling probe.
Deleted, with what holds each: `TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk` by `TestValidateWorktreeSlug` and `TestRemove_Snapshot`'s reserved-slug row; `TestRemove_DirtyRefusalLeavesPairIntact` by `TestRefuseRemoval` and the kept probe test; `TestRemove_WarpStatusProbeFailurePushesNoTag` by `TestRemove_StatusFailureNamesPathAndCommandOnce`'s missing-gitdir row; `TestRemove_PendingRecordsAreCommittedAndArchivedOnce` by `TestRemove_Snapshot`'s uncommitted-record assertion and `TestRemove_CommitsPendingRecordsIntoArchiveTag`; `TestRemove_ForceStillArchives` and `TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown` by `TestRemoval`.

`internal/fabricengine/doc.go`'s `Remove` paragraph gains that its refusals and action list are the core's `fabriccore.RefuseRemoval` and `fabriccore.Removal`.

**ImpactSummary:** `Remove`, `RemoveLocal` and `RemoveRefusal` keep their signatures and errors; the change is inside `internal/fabricengine`'s remove path and its tests, with `pairteardown` and `fabriccli` unaffected.
