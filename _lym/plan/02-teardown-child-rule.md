# Card 2 — teardown-child-rule

**Create:**
- `plan:internal/fabriccore#ActionTagPush` -> `const ActionTagPush ActionKind = "tag_push"`
- `plan:internal/fabriccore#FieldArchiveTags` -> `const FieldArchiveTags Field = "archive_tags"`
- `plan:internal/fabriccore#FieldTeardownOrigin` -> `const FieldTeardownOrigin Field = "teardown_origin"`
- `plan:internal/fabriccore#SeamDiscardOrigin` -> `const SeamDiscardOrigin = "discard_origin"`
- `plan:internal/fabriccore#TeardownFacts` -> `type TeardownFacts struct`
- `plan:internal/fabriccore#TeardownSide` -> `type TeardownSide struct`
- `plan:internal/fabriccore#OwedTagPushes` -> `func OwedTagPushes(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#TeardownChild` -> `func TeardownChild(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#TeardownResult` -> `func TeardownResult(snapshot Snapshot) TeardownOutcome`
- `plan:internal/fabriccore_test#TestTeardownChild` -> `func TestTeardownChild(t *testing.T)`
- `plan:internal/fabriccore_test#TestTeardownResult` -> `func TestTeardownResult(t *testing.T)`
- `plan:internal/fabricengine#RemoteTeardownSnapshotForTest` -> `func RemoteTeardownSnapshotForTest(l *lymcwd.Location, job fabriccore.TeardownJob) (fabriccore.Snapshot, error)`
- `plan:internal/fabricengine#teardownChildReadHook` -> `var teardownChildReadHook func()`
- `plan:internal/fabricengine#SetTeardownChildReadHookForTest` -> `func SetTeardownChildReadHookForTest(hook func()) (restore func())`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore#TeardownOutcome`
- `internal/fabricengine#runRemoteTeardown`
- `internal/fabricengine#remoteOutcome`
- `internal/fabricengine#Topology.SettleGonePairTeardown`
- `internal/fabricengine#Topology.deleteLeftoverUnderLock`
- `internal/fabricengine_test#TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`
- `internal/fabricengine_test#TestRemove_ArchiveOrder`
- `internal/fabricengine_test#TestRemove_LeasedWeftDelete`
- `internal/fabricengine_test#TestOneRepositoryPair_RecordsLiveInTheNamespace`
- `internal/fabriccli_test#TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair`
- `internal/fabricengine/prune.go`
- `internal/fabricengine/doc.go`

**Delete:**
- `internal/fabricengine#pushOwedArchiveTags`
- `internal/fabricengine#pushLocalArchiveTags`
- `internal/fabricengine#archiveWeftTip`
- `internal/fabricengine#weftArchive`
- `internal/fabricengine#resolveArchiveTip`
- `internal/fabricengine#deleteTaskBranchOnOrigin`
- `internal/fabricengine#ArchiveWeftTipForTest`
- `internal/fabricengine_test#TestArchiveWeftTip`
- `internal/fabricengine_test#TestArchiveWeftTip_NoOriginSkips`
- `internal/fabricengine_test#TestArchiveWeftTip_UnreachableOriginErrors`
- `internal/fabricengine_test#TestRemove_WithoutRemoteLeavesTaskBranchOnOrigin`
- `internal/fabricengine_test#TestRemove_RemoteFalseLeavesRemoteBranchIntact`
- `internal/fabricengine_test#TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#pushArchiveTag`
- `internal/fabricengine#createTagAt`
- `internal/fabricengine#archiveTagNamespaceAt`
- `internal/fabricengine#remoteTagsUnder`
- `internal/fabricengine#remoteHeadTip`
- `internal/fabricengine#isAncestorOrEqual`
- `internal/fabricengine#heldCeiling`
- `internal/fabricengine#deleteWeftBranchOnRemote`
- `internal/fabricengine#deleteTaskBranchAtTip`
- `internal/fabricengine#removeWeftWorktree`
- `internal/fabricengine#readLocalRefs`
- `internal/fabricengine#runRule`
- `internal/fabricengine#inProcessHold.finish`
- `internal/fabricengine#discardTaskBranchOnOrigin`
- `internal/fabricengine#removeBeforeWeftDeleteHook`
- `internal/fabricengine#RunTeardownChild`
- `internal/fabricengine_test#TestDeleteTaskBranchAtTip_MovedTipFailsLease`
- `internal/fabricengine_test#TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin`
- `internal/fabricengine_test#TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin`

**Intent:** Make the teardown child a verb of its own over its own snapshot, read under the teardown lock it already holds, with every remote step decided by a core rule (D2, D3).
The core goes in `internal/fabriccore`'s new `teardownchild.go`.

**Facts.** `Snapshot` gains `Teardown TeardownFacts`.
`TeardownFacts` holds the handed job (`TeardownJob`: the handed facts and the parent verdicts `DeleteWeftOnOrigin` and `DeleteTaskOnOrigin`, which the rule obeys and never re-decides), and one `TeardownSide` per store the job reads.
A side holds whether the store has an origin remote, the slug's local `archive/<slug>/*` tags, origin's archive tags of the slug once read (with `OriginTagsRead`), the archive tip (the handed tip, the held ceiling of `RecordsHold`, or the local branch's, else origin's fetched copy), origin's tip of the branch, and the two ancestry answers today's `archiveWeftTip` and the discard read: whether origin holds the tip, and whether origin's tip is behind it.
The code side of a removal that deletes the task branch on origin holds origin's task tip, read with `remoteHeadTip` and then fetched by name with `FetchWithArgs`, as today's `deleteTaskBranchOnOrigin` does, so the landed check of the delete's gate finds the tip's objects locally.
The reader fills the facts through today's reads: local tags in process through `readLocalRefs` (FieldLocalRefs); origin's tags through `remoteTagsUnder` (FieldArchiveTags); origin's tips, their fetches and the ancestry through `remoteHeadTip`, `FetchWithArgs` and `isAncestorOrEqual` (FieldTeardownOrigin), so no path starts more git processes than today's code.
A read that fails as a transport failure reaches the rule as a `ReadFailure`, as in part 2's `runRule`; any other read failure ends the run with its error.

**Rules.** `OwedTagPushes` asks for origin's archive tags only when the job's stores hold a local `archive/<slug>/*` tag other than the one of the job's own tip, and then lists one `ActionTagPush` per such tag origin lacks, in tag-name order; a store with no origin remote is left alone with no read.
The stores are today's `pushOwedArchiveTags`': the code store for a discard; the records store for a removal or a cleanup, and the code store too when `DeleteTaskOnOrigin` is set.
A `ReadFailure` of origin's tags ends the job with no further action, and so does a failed owed push.
`TeardownChild` runs `OwedTagPushes` first and goes on only once every listed push is done, so a failed push ends the job before any delete on origin; this holds for a leftover tag an earlier teardown left (D3's ordering promise).
For a discard it then lists one `ActionSeamCall` of `SeamDiscardOrigin`, whose runner is today's `discardTaskBranchOnOrigin` and stores its `DiscardResult` and error in `remoteOutcome.discard` and `remoteOutcome.err`, which the discard's notice and way forward read as today; the discard's own rules move with part 4, which owns `taskbranchdiscard.go` (D9).
For a removal or a cleanup it asks for the records side's origin facts and then lists, in order:
- with no origin remote, nothing, and the skip reason today's code gives;
- a `ReadFailure` of the records side's origin facts ends the job with no further action, so nothing is deleted on origin;
- for a removal, an `ActionPush` of the local tip alone to the records branch when origin lacks the tip; its failure is no stop: the rule reads the outcome and goes on with origin's tip unchanged, as today's warning-only branch push;
- `ActionTag` and `ActionTagPush` of the local tip;
- `ActionTag` and `ActionTagPush` of origin's tip when origin's tip is neither the local tip nor behind it;
- with `DeleteWeftOnOrigin`, an `ActionRefDelete` on origin of the records branch, `Expect` the lease tip: the pushed local tip when its push landed, else origin's tip; no delete when origin held no branch;
- with `DeleteTaskOnOrigin`, once the code side's task tip is read, an `ActionRefDelete` on origin of the task branch, `Expect` that tip; none when origin lacks it or the code store has no origin; a `ReadFailure` of the task tip lists no delete and leaves the task delete's kept reason as the read's error with failed set, as today's failed lookup.
A failed tag or tag push ends the job.
`TeardownResult` turns the snapshot into today's fields.
A job that ended on a failed owed push, tag or tag push, or on a `ReadFailure` of the tags or the records side, sets the archive error, which the engine returns wrapping `ErrArchiveFailed` with today's text; `FailedTeardownSteps` then names the archive step and its way forward, and `keepFailedTeardown` keeps the pending record with it.
It also sets the tags, the kept-on-origin note of a weft branch only origin holds and the job did not ask to delete, and copies each origin delete's result as its runner kept it.

**Engine.** `runRemoteTeardown` reads the job's snapshot and runs `TeardownChild` through `runRule`, with runners: `ActionTagPush` calls `pushArchiveTag`, which keeps `gitrepo.PushWithRetryReasons`' loop inside the one action (D3); `ActionTag` calls `createTagAt`, whose clash refusal is today's; `ActionPush` calls `PushCommit` under the store's namespace.
The two origin deletes' runners are today's `deleteWeftBranchOnRemote` and `deleteTaskBranchAtTip`, unchanged, so the gate requests through `destroy.go`'s `deleteRemoteBranch`, the leases, the kept reasons and the error texts stay as today, `removeBeforeWeftDeleteHook` runs just before the records branch's delete (D4), and `removeWeftWorktree` keeps calling `deleteWeftBranchOnRemote`.
Each delete's runner keeps its result, the records branch's entry fields or the task delete's deleted flag, kept reason and failed flag, for `TeardownResult` to copy, so no result is re-derived from an outcome class.
The records delete's runner resolves the records root as today, and a failed lookup sets the records-root error of `TeardownOutcome` and ends the job, as today's `weftRootErr`.
`teardownChildReadHook`, nil in production, runs inside `runRemoteTeardown` just before the job's snapshot is read; `SetTeardownChildReadHookForTest`, in `export_test.go`, sets it and returns a restore.
`inProcessHold.finish` runs the same `runRemoteTeardown` while it holds the lock, so `holdTeardown`'s in-process path reads its own snapshot at the child's point (D2).
`SettleGonePairTeardown` and `deleteLeftoverUnderLock` run `OwedTagPushes` through `runRule` in place of `pushOwedArchiveTags` and `pushLocalArchiveTags`, keeping their error texts and their wrap of `ErrArchiveFailed`.
The child's entry point, `internal/fabriccli/teardownchild.go`, keeps calling `RunTeardownChild`, in a process whose start installs the seams; it builds none.

**Tests.** `internal/fabriccore`'s new `teardownchild_test.go` is tier0, about 0.2 seconds added to one tier0 run.
- `TestTeardownChild` walks each branch above over made-up snapshots, the acceptance row `ALeftoverTagAnEarlierTeardownLeftIsPushedBeforeAnyDeleteOnOrigin` included, plus: a failed owed push ends with no delete; a `ReadFailure` of origin's tags and one of the records side each end with no delete; no local tag reads no origin; the own tip's tag is left out; a refused branch push still tags; a diverged and an ahead origin tip each get a tag, the ahead one with no branch push; no origin skips; the leased deletes and their absence without the verdicts; no task delete when the code store has no origin, when origin lacks the task branch, or on a failed task tip read; the discard's seam call after the owed pushes.
- `TestTeardownResult` sets the archive error for each ending above, copies the delete results and the records-root error, and gives the kept-on-origin note.

`TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock` becomes the child flow's seam test (D6): through `RemoteTeardownSnapshotForTest` it asserts the phases and facts the child read on a real hub, then runs the child and asserts the end state, the lock held at each step, and the exact `Mutations` entries (D4, D5).
It gains a row that drives a hand-written job, the child's own record, whose origin tip already has a local archive tag of its name at another commit: the clash stops the job before any delete on origin, the one rule `TestArchiveWeftTip`'s clash row held that only git shows.
`TestRemove_ArchiveOrder` keeps `RefusedTagPushIsRetriedOnMissingObjects`, the inner retry; its other rows are held by `TestTeardownChild`.
`TestRemove_LeasedWeftDelete` keeps `OriginLackingTheLocalTipIsPushedThenDeletedUnderALeaseOnThePushedTip`, the lease on the pushed tip over git; its other rows are held by `TestTeardownChild` and `TestTeardownResult`.
`TestOneRepositoryPair_RecordsLiveInTheNamespace`'s `ArchiveOfAnOriginOnlyBranchReadsOriginsNamespacedTip` row drives `RunTeardownChild` with a hand-written cleanup job for the origin-only branch in place of `ArchiveWeftTipForTest`, and keeps asserting the archive tag at origin's namespaced tip.
`TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair` also asserts the settling's printed `mutations` array, unchanged by the move (D4, D5).
Kept as they stand, for the task delete's gate and lease over git: `TestDeleteTaskBranchAtTip_MovedTipFailsLease`, `TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin`, `TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin`.
Deleted, with what holds each: `TestArchiveWeftTip` and `TestArchiveWeftTip_NoOriginSkips` by `TestTeardownChild` and the seam test's clash row; `TestArchiveWeftTip_UnreachableOriginErrors` by `TestTeardownChild`'s read-failure rows, its "no tag on the real remote" guarding no rule of fabric's, since an unreachable remote takes no tag; `TestRemove_WithoutRemoteLeavesTaskBranchOnOrigin`, `TestRemove_RemoteFalseLeavesRemoteBranchIntact` and `TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote` by `TestTeardownChild`'s rows without the verdicts.

`internal/fabricengine/doc.go`'s teardown section gains that the child's steps are the core rule `fabriccore.TeardownChild`, run by `runRule`.
The file comment of `internal/fabricengine/prune.go`, which names the deleted `archiveWeftTip`, names the teardown child's archive instead.

**ImpactSummary:** The child's remote steps become a core rule; callers stay `RunTeardownChild`, the in-process hold, the gone-pair settle and the remote-warp sweep, all inside `internal/fabricengine`, with today's outputs and mutations, and `removeWeftWorktree` keeps its delete.
