# Card 3 — remove-rule

**Create:**
- `plan:internal/fabriccore#FieldPair` -> `const FieldPair Field = "pair"`
- `plan:internal/fabriccore#FieldRemoveDirtiness` -> `const FieldRemoveDirtiness Field = "remove_dirtiness"`
- `plan:internal/fabriccore#FieldPairOrigin` -> `const FieldPairOrigin Field = "pair_origin"`
- `plan:internal/fabriccore#SeamTeardownChild` -> `const SeamTeardownChild = "teardown_child"`
- `plan:internal/fabriccore#RemoveFacts` -> `type RemoveFacts struct`
- `plan:internal/fabriccore#PairFacts` -> `type PairFacts struct`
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
- `internal/fabricengine_test#TestRemove_CommitsPendingRecordsIntoArchiveTag`
- `internal/fabricengine_test#TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation`
- `internal/fabricengine#SetTeardownChildReadHookForTest`
- `internal/fabricengine_test#TestRemove_UnlandedWarpBranchIsKept`
- `internal/fabricengine_test#TestRemove_RemoteTrueDeletesWeftBranchOnRemote`
- `internal/gitkit#`

**Intent:** Move the rules of `Remove`, `RemoveLocal` and `RemoveRefusal` into `internal/fabriccore`'s new `removal.go`; `destroy.go` keeps every guard at execution and gains no rule (D4).

**Facts and phases (D2).** `Snapshot` gains `Remove RemoveFacts`: the slug, force, remote, local mode, the hub's prime name, the pair (`PairFacts`, today's `pairState`: task worktree registered, stray path, sibling worktree, both local branches, the warp branch read from the pair), the name origin holds the pair under, the merge probes' two answers, the task worktree's dirtiness, the sibling's dirty paths outside the record pathspec, and the under-lock facts (the recorded parent branch, the records hold, the record pathspec entries present in the sibling, whether the records store has an origin, the local records tip).
The pre-lock phase reads the pair and the merge probes (FieldPair).
`RefuseRemoval` asks for the origin read (FieldPairOrigin, today's `originPairBranch`) only when no worktree and no local branch of the pair remains, and for the dirtiness probes (FieldRemoveDirtiness) only once the merge refusals pass and force is unset, so a refusal reads no more than today's code and no path starts more git processes.
Slug validation stays `validateWorktreeSlug`'s, the slug rule `destroy.go`'s containment shares, run first as today and held by `TestGate_SlugValidation`.
A prime name that cannot be read refuses nothing, as today's `refusePrimeSlug`.
A `ReadFailure` of the origin read refuses the removal with the read's own error, as today's `refuseWhenNothingRemains` returns it, so an unreachable origin never reads as a pair origin lacks.

**Refusals.** `RemoveRefusal` carries a `RemoveRefusalKind` (prime, not found, merge in progress, task dirty, sibling dirty) and today's text, the stray path's clause and the sibling's path list included.
The engine maps each kind to today's error: `ErrPairNotFound` wrapped, `*ErrMergeInProgress`, `siblingDirtyRefusal` unwrapping to `ErrPairSiblingDirty`, and the plain task-dirty error, so callers matching them with `errors.Is` or `errors.As` see no change (D5).
A gone task worktree skips the task-side dirtiness read, as today.

**Action list (D3).** Once the teardown lock is held, `Removal` answers, in today's order: an `ActionCommit` of the present record pathspec entries; in local mode an `ActionTag` of the set-aside tag, otherwise an `ActionTag` of the archive tag at the local records tip (none with no origin, with today's skip reason); an `ActionWorktreeRemove` of the task worktree, whose runner sweeps the pair's own junctions and its scratch link first and then runs `removeWarpWorktreeDir` and the leftover seam, as today; an `ActionWorktreeRemove` of the sibling with its local branch, through `removeWeftWorktree`; an `ActionRefDelete` of the local task branch through `deleteWarpBranch`'s gate.
A failed sibling removal ends the removal with today's error only when the reread pair shows the sibling worktree still on disk.
A destructive refusal of the task branch's delete is no failure: the rule reads the outcome, records its reason as `CodeBranchKeptReason` and goes on.
Outside local mode it ends with an `ActionSeamCall` of `SeamTeardownChild`, whose runner hands `RemovalJob`'s job to the teardown hold.
`RemovalJob` sets the verdicts today's code sets: `DeleteWeftOnOrigin` when remote is set and the reread shows no local records branch, `DeleteTaskOnOrigin` when remote is set.
`RemovalResult` builds the steps, `Finished`, `StrayPath`, the tags and `RemoteSkippedReason` as today.
The engine keeps what decides no rule: the refill check of the task worktree's path, the failed-push record clears, the held-records ref drop, the housekeeping and the workspace regeneration, run after the rule ends, on the exits they run on today.
Every executed action records exactly the `Mutations` entries today's code records for it, kind for kind (D4).
When the list ends on a failed action, the verb returns that runner's own error: the archive tag's runner wraps `ErrArchiveFailed` as `tagWeftTipForArchive` does, local mode's record commit keeps `commitRecordsPathsTry`'s `ErrPairBusy`, and the refill check keeps `ErrStrayPathKept`, so callers matching them see no change (D5).

**Tests.** `internal/fabriccore`'s new `removal_test.go` is tier0, about 0.2 seconds added to one tier0 run.
- `TestRefuseRemoval`: each refusal and its text; force skips only the dirtiness reads; the origin read is asked only when nothing local remains; a failed origin read refuses with its error; an unreadable prime name refuses nothing; a gone task worktree skips the task side.
- `TestRemoval`: the action order; local mode's set-aside tag and no seam call; no origin skips the archive with its reason; force still commits and tags; a kept task branch goes on; the job's verdicts; the result's steps and fields.

`TestRemove_Snapshot`, tier1, is the remove flow's seam test (D6): on a hubforge pair it asserts the phases read and their facts through `RemoveSnapshotForTest`, runs the verb, and asserts the end state and the exact `Mutations` entries of a removal (D4, D5).
One row sets a hook through `SetTeardownChildReadHookForTest` that tries the slug's teardown lock shared and records the answer: the in-process child reads its snapshot while the lock is held, at the child's point (D2).
`TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`, tier1: a hook set through `SetRemoveAfterLockHookForTest` writes an untracked file into the task worktree after the snapshot reads it clean; the worktree removal's `destroy.go` dirtiness check refuses at execution, and both worktrees stay (D4's acceptance criterion).
Kept engine tests guard what only git shows: `TestRemove_CommitsPendingRecordsIntoArchiveTag` (the trailer and the tag over real commits), `TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation` (the reader's pathspec exclusion), `TestRemove_UnlandedWarpBranchIsKept` (the gate at execution), `TestRemove_RemoteTrueDeletesWeftBranchOnRemote`.
`TestRemove_StatusFailureNamesPathAndCommandOnce` keeps the read error's text and gains the assertion that no archive tag was made, which the deleted `TestRemove_WarpStatusProbeFailurePushesNoTag` held.
`TestRemoveLocal` keeps its rows; `CommitsRecordsAndTagsTheWeftTipWithNothingPushed` asserts the exact `Mutations` entries of a local removal, and `BusyLocksReturnErrPairBusyWithThePairIntact` keeps `errors.Is` of `ErrPairBusy` through the runner's error.
`TestRemoveRefusal_ProbeLeavesPairUntouched` keeps one refusal and its untouched-pair assertion; its per-kind rows are held by `TestRefuseRemoval`.
`TestRemove_ReturnsPairNotFoundWhenNothingRemains` keeps the origin read over a real origin and the row of a stray directory and its file surviving, which its `//testtiming:keep` reason names; `TestRefuseRemoval` holds its wording.
`TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal` follows the reader's new name for the sibling probe.
Deleted, with what holds each: `TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk` by `TestGate_SlugValidation`; `TestRemove_DirtyRefusalLeavesPairIntact` by `TestRefuseRemoval` and the kept probe test; `TestRemove_WarpStatusProbeFailurePushesNoTag` by `TestRemove_StatusFailureNamesPathAndCommandOnce`; `TestRemove_PendingRecordsAreCommittedAndArchivedOnce` by `TestRemove_CommitsPendingRecordsIntoArchiveTag`; `TestRemove_ForceStillArchives` and `TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown` by `TestRemoval`.

`internal/fabricengine/doc.go`'s `Remove` paragraph gains that its refusals and action list are the core's `fabriccore.RefuseRemoval` and `fabriccore.Removal`.

**ImpactSummary:** `Remove`, `RemoveLocal` and `RemoveRefusal` keep their signatures and errors; the change is inside `internal/fabricengine`'s remove path and its tests, with `pairteardown` and `fabriccli` unaffected.
