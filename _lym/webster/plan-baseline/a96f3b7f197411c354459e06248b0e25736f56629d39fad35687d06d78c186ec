# Card 2 — teardown-child-rule

**Create:**
- `plan:internal/fabriccore#ActionTagPush` -> `const ActionTagPush ActionKind = "tag_push"`
- `plan:internal/fabriccore#FieldArchiveTags` -> `const FieldArchiveTags Field = "archive_tags"`
- `plan:internal/fabriccore#FieldTeardownOrigin` -> `const FieldTeardownOrigin Field = "teardown_origin"`
- `plan:internal/fabriccore#FieldTeardownAncestry` -> `const FieldTeardownAncestry Field = "teardown_ancestry"`
- `plan:internal/fabriccore#FieldTeardownDeletes` -> `const FieldTeardownDeletes Field = "teardown_deletes"`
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
- `plan:internal/fabricengine#pushOwedTagsByRule` -> `func pushOwedTagsByRule(rec *Mutations, l *lymcwd.Location, job fabriccore.TeardownJob, sleep func(time.Duration)) error`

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
- `internal/fabricengine_test#wantArchiveTag`
- `internal/fabricengine_test#TestRemove_ReusesSameTipArchiveTag`
- `internal/fabricengine_test#TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate`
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
- `internal/fabricengine#originRemoteName`
- `internal/fabricengine#CleanupRemoteWarpWithHookForTest`
- `internal/fabricengine_test#TestDeleteTaskBranchAtTip_MovedTipFailsLease`
- `internal/fabricengine_test#TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin`
- `internal/fabricengine_test#TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin`

**Intent:** Make the teardown child a verb of its own over its own snapshot, read under the teardown lock it already holds, with every remote step decided by a core rule (D2, D3).
The core goes in `internal/fabriccore`'s new `teardownchild.go`.

**Facts.** `Snapshot` gains `Teardown TeardownFacts`.
`TeardownFacts` holds the handed job (`TeardownJob`: the handed facts and the parent verdicts `DeleteWeftOnOrigin` and `DeleteTaskOnOrigin`, which the rule obeys and never re-decides), and one `TeardownSide` per store the job reads.
A side holds whether the store has an origin remote, the slug's local `archive/<slug>/*` tags, origin's archive tags of the slug once read (with `OriginTagsRead`), the archive tip (the handed tip, the held ceiling of `RecordsHold`, or the local branch's, else origin's fetched copy), origin's tip of the branch, the two ancestry answers today's `archiveWeftTip` and the discard read, whether origin holds the tip and whether origin's tip is behind it, and the kept result of the side's origin delete once reread.
`TeardownFacts` also carries the origin remote's name, which the engine fills from `originRemoteName`, so the kept-on-origin note spells it with no literal in the core.
The code side of a removal that deletes the task branch on origin holds origin's task tip, read with `remoteHeadTip` and then fetched by name with `FetchWithArgs`, as today's `deleteTaskBranchOnOrigin` does, so the landed check of the delete's gate finds the tip's objects locally.
The reader never returns an error to `runRule` for that lookup or fetch:
it records any failure, transport or not, in the code `TeardownSide` with today's text, `remoteHeadTip`'s own error or `fetch task branch <branch> from origin: <err>`.
The reader fills the facts through today's reads: local tags in process through `readLocalRefs` (FieldLocalRefs); origin's tags through `remoteTagsUnder` (FieldArchiveTags); origin's tips, their fetches and the ancestry through `remoteHeadTip`, `FetchWithArgs` and `isAncestorOrEqual` (FieldTeardownOrigin).
The ancestry answers are read only where today's `archiveWeftTip` reads them.
Whether origin holds the tip is read only for a removal job, and only when origin's tip is set and differs from the local tip.
Whether origin's tip is behind the local tip is read in a further phase of `FieldTeardownAncestry`, a field whose read runs that one `isAncestorOrEqual` and nothing else, which the rule asks for after the branch push's outcome, only when origin's tip still differs from the local tip; a cleanup pushes no branch, so it asks for that phase at once when origin's tip differs.
So no path starts more git processes than today's code.
A read that fails as a transport failure reaches the rule as a `ReadFailure`, as in part 2's `runRule`;
the code side's task-tip lookup and fetch are the exception above.
The reader wraps each read's error in today's text, for example `push archive tag <tag> to "origin": read the tip of weft branch <branch> there: <err>`, `fetch the tip <sha> of weft branch <branch> from "origin": <err>` and `compare the local and origin tips of weft branch <branch>: <err>`, so a `ReadFailure`'s `Detail` carries that text and `TeardownResult`'s archive error for a transport failure is today's text too.
The reader wraps a `FieldArchiveTags` failure once, without the sentinel, as `push the archive tags of "<slug>" that only <dir> holds: list the archive tags on "origin": <err>`, so that `ReadFailure`'s `Detail` carries that whole text.
Any other read error ends the run: `runRemoteTeardown` unwraps the `fieldReadError` that `runRule` returns and sets its inner error as the outcome's archive error, wrapping `ErrArchiveFailed`.
`FailedTeardownSteps` then names the archive of its records with `recordsArchiveWayForward`'s way forward, or the discard's step for a discard job, and `keepFailedTeardown` keeps the record, as today.

**Rules.** `OwedTagPushes` asks for origin's archive tags only when the job's stores hold a local `archive/<slug>/*` tag other than the one of the job's own tip, and then lists one `ActionTagPush` per such tag origin lacks, in tag-name order; a store with no origin remote is left alone with no read.
The stores are today's `pushOwedArchiveTags`': the code store for a discard; the records store for a removal or a cleanup, and the code store too when `DeleteTaskOnOrigin` is set.
A `ReadFailure` of origin's tags ends the job with no further action, and so does a failed owed push.
`TeardownChild` runs `OwedTagPushes` first and goes on only once every listed push is done, so a failed push ends the job before any delete on origin; this holds for a leftover tag an earlier teardown left (D3's ordering promise).
For a discard it then lists one `ActionSeamCall` of `SeamDiscardOrigin`, whose runner is today's `discardTaskBranchOnOrigin` and stores its `DiscardResult` and error in `remoteOutcome.discard` and `remoteOutcome.err`, which the discard's notice and way forward read as today; the discard's own rules move with part 4, which owns `taskbranchdiscard.go` (D9).
For a removal or a cleanup it asks for the records side's origin facts and then lists, in order:
- with no origin remote on the records store, or with no records tip (the records branch is neither local nor on origin), no records step: no branch push, tag, tag push or records delete;
  the no-origin case records the skip reason today's code gives, and both go on to the `DeleteTaskOnOrigin` bullet, which applies unchanged;
- a `ReadFailure` of the records side's origin facts ends the job with no further action, so nothing is deleted on origin;
- for a removal, an `ActionPush` of the local tip alone to the records branch when origin lacks the tip; its failure is no stop: the rule reads the outcome and goes on with origin's tip unchanged, as today's warning-only branch push;
- `ActionTag` and `ActionTagPush` of the local tip;
- `ActionTag` and `ActionTagPush` of origin's tip when origin's tip is neither the local tip nor behind it;
- with `DeleteWeftOnOrigin`, an `ActionRefDelete` on origin of the records branch, `Expect` the lease tip: the pushed local tip when its push landed, else origin's tip; no delete when origin held no branch;
- with `DeleteTaskOnOrigin`, once the code side's task tip is read, an `ActionRefDelete` on origin of the task branch, `Expect` that tip; none when origin lacks it, when the code store has no origin, or when the code side recorded a failed task-tip lookup or fetch;
  a records store with no origin or no records tip leaves this delete as it is.
A failed tag or tag push ends the job.
`TeardownResult` turns the snapshot into today's fields.
A job that ended on a failed owed push, tag or tag push, or on a `ReadFailure` of the tags or the records side, sets the archive error, which the engine returns wrapping `ErrArchiveFailed` with today's text, adding to a tags `ReadFailure`'s `Detail` nothing but `ErrArchiveFailed`'s message;
`FailedTeardownSteps` then names the archive step and its way forward, and `keepFailedTeardown` keeps the pending record with it.
A task-tip failure the code side recorded sets no archive error:
`TeardownResult` copies its text as the task delete's kept reason with failed set, as today's failed lookup.
It also sets the tags, the kept-on-origin note of a weft branch only origin holds and the job did not ask to delete, and copies each origin delete's result from the side's fields.

**Engine.** `runRemoteTeardown` reads the job's snapshot and runs `TeardownChild` through `runRule`, with runners: `ActionTagPush` calls `pushArchiveTag`, which keeps `gitrepo.PushWithRetryReasons`' loop inside the one action (D3); `ActionTag` calls `createTagAt`, whose clash refusal is today's; `ActionPush` calls `PushCommit` under the store's namespace.
The two origin deletes' runners are today's `deleteWeftBranchOnRemote` and `deleteTaskBranchAtTip`, unchanged, so the gate requests through `destroy.go`'s `deleteRemoteBranch`, the leases, the kept reasons and the error texts stay as today, `removeBeforeWeftDeleteHook` runs just before the records branch's delete (D4), and `removeWeftWorktree` keeps calling `deleteWeftBranchOnRemote`.
Each delete's runner keeps its result, the records branch's entry fields or the task delete's deleted flag, kept reason and failed flag, in engine state, and the reader fills it into the job's `TeardownSide` on a `Reread` of `FieldTeardownDeletes` that the rule's answer names after each delete; that field's read copies the kept result in process and starts no git process.
`TeardownResult` copies those side fields, so no result is re-derived from an outcome class or parsed from `Outcome.Detail`.
The records delete's runner resolves the records root as today.
The reader's earlier lookup of the same root rules out its failure, so that branch is a fail-loud wiring guard: it keeps today's records-root text, sets the records-root error of `TeardownOutcome` and ends the job, as today's `weftRootErr`, and no test drives it.
`remoteOutcome` keeps the tag fields its callers read, as an unnamed struct field `archive struct{ localTag, originTag string }` filled from `TeardownResult`'s tags, so `removePair` and `cleanupOrphan` build unchanged after this card; cards 3 and 4 replace those reads when they move their verbs.
`teardownChildReadHook`, nil in production, runs inside `runRemoteTeardown` just before the job's snapshot is read; `SetTeardownChildReadHookForTest`, in `export_test.go`, sets it and returns a restore.
`inProcessHold.finish` runs the same `runRemoteTeardown` while it holds the lock, so `holdTeardown`'s in-process path reads its own snapshot at the child's point (D2).
`SettleGonePairTeardown` and `deleteLeftoverUnderLock` call `pushOwedTagsByRule` in place of `pushOwedArchiveTags` and `pushLocalArchiveTags`.
`pushOwedTagsByRule` runs `OwedTagPushes` over the given job through `runRule` and then reads the returned snapshot's `ReadFailures`.
A `ReadFailure` of `FieldArchiveTags` makes it return that `Detail` wrapped in `ErrArchiveFailed`, which is today's `pushLocalArchiveTags` error for a failed listing on origin.
An error `runRule` returns, a listing that failed with no transport failure, makes it unwrap the `fieldReadError` and return its inner error wrapped in `ErrArchiveFailed`, adding no second listing prefix and no `read archive_tags of …` text.
`SettleGonePairTeardown` then keeps the pending record, and `deleteLeftoverUnderLock` sets `entry.Error` to that text and deletes nothing.
A failed owed push returns its runner's own error, with today's text and wrap, as the shared decision on action kinds sets.
The child's entry point, `internal/fabriccli/teardownchild.go`, keeps calling `RunTeardownChild`, in a process whose start installs the seams; it builds none.

**Tests.** `internal/fabriccore`'s new `teardownchild_test.go` is tier0, about 0.2 seconds added to one tier0 run.
- `TestTeardownChild` walks each branch above over made-up snapshots, the acceptance row `ALeftoverTagAnEarlierTeardownLeftIsPushedBeforeAnyDeleteOnOrigin` included, plus: a failed owed push ends with no delete; a `ReadFailure` of origin's tags and one of the records side each end with no delete; no local tag reads no origin; the own tip's tag is left out; a refused branch push still tags; no ancestry phase is asked once the branch push landed; a removal whose origin tip equals the local tip and a cleanup ask for no ancestry answer of whether origin holds the tip; a diverged and an ahead origin tip each get a tag, the ahead one with no branch push; `OwedTagPushes` alone, as `pushOwedTagsByRule` runs it for the gone-pair settle and the remote-warp sweep, ends with no action on a `ReadFailure` of origin's tags; no origin skips; the leased deletes and their absence without the verdicts; no task delete when the code store has no origin, when origin lacks the task branch, or on a task-tip failure the code side recorded; a removal with `delete_task_on_origin` whose code store's origin holds the task branch and whose records store has no origin still lists the task branch's delete, and one whose records tip is empty lists that delete and no records action; the discard's seam call after the owed pushes.
- `TestTeardownResult` sets the archive error for each ending above, the text of a transport `ReadFailure` of the records side being today's wrapped text, copies the delete results and the records-root error, copies a runner-kept refusal reason of each origin delete byte for byte, turns a recorded task-tip failure into the task delete's kept reason with failed set and an empty archive error, and gives the kept-on-origin note.

`TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock` becomes the child flow's seam test (D6): through `RemoteTeardownSnapshotForTest` it asserts the phases and facts the child read on a real hub, then runs the child and asserts the end state, the lock held at each step, and the exact `Mutations` entries (D4, D5).
On a removal whose branch push lands, it asserts the phases read, with no ancestry read after the push.
It gains a row that drives a hand-written job, the child's own record, whose origin tip already has a local archive tag of its name at another commit: the clash stops the job before any delete on origin, the one rule `TestArchiveWeftTip`'s clash row held that only git shows.
It gains two rows that break the records store's origin before the child runs, one pointing it at a missing path, as `mustBreakOrigin` does, which is a transport failure, and one at an existing directory that holds no repository, which is a refusal and so pins the unwrap of a non-transport read error.
Each asserts that the outcome's archive error names the archive tag and wraps `ErrArchiveFailed`, which `TestArchiveWeftTip_UnreachableOriginErrors` held, and that the pending record is kept.
A further row runs a job with `delete_task_on_origin` whose code store holds no archive tag of the slug, after pointing the code store's origin at an existing directory that holds no repository.
It asserts that the failed step is the task branch's delete on origin, with the lookup's text as its kept reason, and not the records archive.
`TestRemove_ArchiveOrder` keeps `RefusedTagPushIsRetriedOnMissingObjects`, the inner retry; its other rows are held by `TestTeardownChild`.
`TestRemove_LeasedWeftDelete` keeps `OriginLackingTheLocalTipIsPushedThenDeletedUnderALeaseOnThePushedTip`, the lease on the pushed tip over git.
Its rows `OriginMovedBeforeTheDeleteKeepsItsBranchAndReportsKept` and `OriginOnlyBranchThatMovedIsKeptAndReported` pin a lease git rejects after origin moved; they are held by `TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`'s `OriginMovedBeforeTheDeleteKeepsItsBranch` row alone, which runs the same `deleteWeftBranchOnRemote`.
Its other rows are held by `TestTeardownChild` and `TestTeardownResult`.
`TestOneRepositoryPair_RecordsLiveInTheNamespace`'s `ArchiveOfAnOriginOnlyBranchReadsOriginsNamespacedTip` row drives `RunTeardownChild` with a hand-written cleanup job for the origin-only branch in place of `ArchiveWeftTipForTest`, and keeps asserting the archive tag at origin's namespaced tip.
`TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair` also asserts the settling's printed `mutations` array, unchanged by the move (D4, D5).
`TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate` gains a tier1 row over `sweepFixture` that tags gone-landed's origin tip locally with its archive tag name.
It calls `CleanupRemoteWarpWithHookForTest` with a hook that runs `mustBreakOrigin` on the code repository, which runs after the sweep's origin reads and before `deleteLeftoverUnderLock` lists origin's tags.
It asserts that `entry.Error` holds the listing text behind `ErrArchiveFailed`'s message, that the branch is still on the bare origin and that no tag was pushed.
A second case of the row points the code origin at an existing directory that holds no repository, a refusal and not a transport failure,
and asserts the listing text once, `ErrArchiveFailed`'s message and no `read archive_tags` prefix.
This row holds the `ReadFailure` check that the gone-pair settle shares through the same helper.
The settle cannot reach that failure over git, since its `refuseWhenNothingRemains` reads both origins first; it returns the helper's error before it clears the pending record, as today.
Kept as they stand, for the task delete's gate and lease over git: `TestDeleteTaskBranchAtTip_MovedTipFailsLease`, `TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin`, `TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin`.
Deleted, with what holds each: `TestArchiveWeftTip` and `TestArchiveWeftTip_NoOriginSkips` by `TestTeardownChild` and the seam test's clash row; `TestArchiveWeftTip_UnreachableOriginErrors` by `TestTeardownChild`'s read-failure rows and the seam test's broken-origin rows, its "no tag on the real remote" guarding no rule of fabric's, since an unreachable remote takes no tag; `TestRemove_WithoutRemoteLeavesTaskBranchOnOrigin`, `TestRemove_RemoteFalseLeavesRemoteBranchIntact` and `TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote` by `TestTeardownChild`'s rows without the verdicts.

`internal/fabricengine/doc.go`'s teardown section gains that the child's steps are the core rule `fabriccore.TeardownChild`, run by `runRule`.
The file comment of `internal/fabricengine/prune.go`, which names the deleted `archiveWeftTip`, names the teardown child's archive instead.
So do the doc comment of `wantArchiveTag` and the two comments of `TestRemove_ReusesSameTipArchiveTag` that name `archiveWeftTip`.
This card edits members of `internal/fabricengine/archive_integration_test.go` and `internal/fabricengine/archive.go`, so it rewrites their file comments too: the test file covers what its kept helpers serve, and `archive.go` holds the archive helpers the teardown child's runners call.

**ImpactSummary:** The child's remote steps become a core rule; callers stay `RunTeardownChild`, the in-process hold, the gone-pair settle and the remote-warp sweep, all inside `internal/fabricengine`, with today's outputs and mutations, and `removeWeftWorktree` keeps its delete.
