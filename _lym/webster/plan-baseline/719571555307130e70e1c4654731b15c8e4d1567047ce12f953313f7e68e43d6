# Card 1 — teardown-job-core

**Create:**
- `plan:internal/fabriccore#TeardownJob` -> `type TeardownJob struct`
- `plan:internal/fabriccore#TeardownKind` -> `type TeardownKind string`
- `plan:internal/fabriccore#TeardownKindRemove` -> `const TeardownKindRemove TeardownKind = "remove"`
- `plan:internal/fabriccore#TeardownKindCleanup` -> `const TeardownKindCleanup TeardownKind = "cleanup"`
- `plan:internal/fabriccore#TeardownKindDiscard` -> `const TeardownKindDiscard TeardownKind = "discard"`
- `plan:internal/fabriccore#TeardownOutcome` -> `type TeardownOutcome struct`
- `plan:internal/fabriccore#TeardownStepFailure` -> `type TeardownStepFailure struct`
- `plan:internal/fabriccore#ArchiveTagPush` -> `type ArchiveTagPush struct`
- `plan:internal/fabriccore#FailedTeardownSteps` -> `func FailedTeardownSteps(job TeardownJob, out TeardownOutcome, push *ArchiveTagPush) []TeardownStepFailure`
- `plan:internal/fabriccore#TeardownNotice` -> `func TeardownNotice(slug string, failures []TeardownStepFailure) string`
- `plan:internal/fabriccore#TeardownWayForwards` -> `func TeardownWayForwards(failures []TeardownStepFailure) string`
- `plan:internal/fabriccore#UnknownKindWayForward` -> `func UnknownKindWayForward(slug string) string`
- `plan:internal/fabriccore#PendingTeardownOf` -> `func PendingTeardownOf(job TeardownJob, handedAt time.Time) fabriclayout.PendingTeardown`
- `plan:internal/fabriccore#PendingWayForward` -> `func PendingWayForward(record fabriclayout.PendingTeardown, push *ArchiveTagPush) string`
- `plan:internal/fabriccore_test#TestFailedTeardownSteps` -> `func TestFailedTeardownSteps(t *testing.T)`
- `plan:internal/fabriccore_test#TestPendingWayForward` -> `func TestPendingWayForward(t *testing.T)`
- `plan:internal/fabricengine#archiveTagPushOf` -> `func archiveTagPushOf(dir, slug, tip string) *fabriccore.ArchiveTagPush`

**Delete:**
- `internal/fabricengine#remoteTeardownJob`
- `internal/fabricengine#remoteTeardownRemove`
- `internal/fabricengine#remoteTeardownCleanup`
- `internal/fabricengine#remoteTeardownDiscard`
- `internal/fabricengine#remoteStepFailure`
- `internal/fabricengine#discardRerunWayForward`
- `internal/fabricengine#unknownKindWayForward`
- `internal/fabricengine#rerunWayForward`
- `internal/fabricengine#withArchiveTagPush`
- `internal/fabricengine#discardWayForward`
- `internal/fabricengine#recordsArchiveWayForward`
- `internal/fabricengine#failedRemoteSteps`
- `internal/fabricengine#pendingTeardownOf`
- `internal/fabricengine#pendingTeardownWayForward`
- `internal/fabricengine#TestFailedRemoteSteps_DiscardTagPushNamesTheHubsArchiveNamespace`

**Edit:**
- `internal/fabricengine#TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination`
- `internal/fabricengine#remoteOutcome`
- `internal/fabricengine#runRemoteTeardown` -> `func runRemoteTeardown(rec *Mutations, l *lymcwd.Location, job fabriccore.TeardownJob, sleep func(time.Duration)) remoteOutcome`
- `internal/fabricengine#pushOwedArchiveTags` -> `func pushOwedArchiveTags(rec *Mutations, l *lymcwd.Location, job fabriccore.TeardownJob, sleep func(time.Duration)) error`
- `internal/fabricengine#noticeRemoteTeardown` -> `func noticeRemoteTeardown(hubPath string, job fabriccore.TeardownJob, out remoteOutcome, weftRoot string) []fabriccore.TeardownStepFailure`
- `internal/fabricengine#noticeUnreadRemoteTeardown`
- `internal/fabricengine#NoticeRemoteTeardownEnded`
- `internal/fabricengine#teardownHold`
- `internal/fabricengine#inProcessHold.finish` -> `func (h *inProcessHold) finish(job *fabriccore.TeardownJob) remoteOutcome`
- `internal/fabricengine#childHold.finish` -> `func (h *childHold) finish(job *fabriccore.TeardownJob) remoteOutcome`
- `internal/fabricengine#RunTeardownChild`
- `internal/fabricengine#discardTaskBranchOnOrigin` -> `func discardTaskBranchOnOrigin(rec *Mutations, l *lymcwd.Location, job fabriccore.TeardownJob, sleep func(time.Duration)) (res fabriclayout.DiscardResult, err error)`
- `internal/fabricengine#writePendingTeardown` -> `func writePendingTeardown(hubPath string, job fabriccore.TeardownJob, handedAt time.Time) error`
- `internal/fabricengine#keepFailedTeardown` -> `func keepFailedTeardown(hubPath string, job fabriccore.TeardownJob, failures []fabriccore.TeardownStepFailure)`
- `internal/fabricengine#pendingTeardownRecords`
- `internal/fabricengine#Topology.SettleGonePairTeardown`
- `internal/fabricengine#Topology.removePair`
- `internal/fabricengine#Topology.cleanupOrphan`
- `internal/fabricengine#Topology.DiscardTaskBranch`
- `internal/fabricengine#TestNoticeRemoteTeardown`
- `internal/fabricengine#TestPendingTeardowns`
- `internal/fabricengine#TestRunTeardownChild_SettlesThePendingRecordOnceItEnds`
- `internal/fabricengine#TestChildHold_Finish`
- `internal/fabricengine#TestSpawnTeardownHold`
- `internal/fabricengine#WritePendingTeardownForTest`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#archiveTagNamespaceAt`
- `internal/fabricengine#recordsRootOf`
- `internal/fabricengine#originRemoteName`

**Intent:** Move the remote teardown job and the wording rules of a failed remote step into `internal/fabriccore`, in a new file `teardownjob.go`.

The job's type becomes `fabriccore.TeardownJob`, with every field and JSON tag of today's `remoteTeardownJob`, so the bytes the parent writes to the child's stdin and the pending-teardown record keep their shape for `fabric status`, `fabric prune` and `batten cancel` (D2).
`Kind` takes the type `TeardownKind`, whose three constants spell today's strings.
Every engine use of the old type and kinds switches to the core names; no alias of a moved name stays (D1, D7).
The search that found every use is `grep -rn "remoteTeardownJob\|remoteTeardownRemove\|remoteTeardownCleanup\|remoteTeardownDiscard" internal/fabricengine`.
One use sits in `taskbranchdiscard.go`, part 4's concern: `Topology.DiscardTaskBranch` changes there for the type's name alone, and its rules stay for part 4 (D9).

`TeardownOutcome` holds the outcome facts the wording reads, in fabric's vocabulary: the archive error text, the records-root lookup error text, the weft delete's `RemoteError`, and the task delete's kept reason with whether it failed.
`remoteOutcome` gains a method or a field read that yields its `TeardownOutcome`, and keeps everything else.
`ArchiveTagPush` carries the directory, the tag, the origin destination and the remote's name of a hand push; the engine fills it in `archiveTagPushOf` from `archiveTagNamespaceAt` and `originRemoteName`, so the core spells no remote name of its own, and leaves it nil where today's `withArchiveTagPush` falls back to the way forward alone (an unreadable namespace, an empty tip, an empty records root).
`FailedTeardownSteps` is today's `failedRemoteSteps` with the hand push passed in, its three kinds' way forwards included (`rerunWayForward`, `discardWayForward`, `recordsArchiveWayForward`, `discardRerunWayForward` become unexported core helpers).
`TeardownNotice` composes today's one notice line, `TeardownWayForwards` today's join in `keepFailedTeardown` (each way forward once, in step order, joined with "; and "), and `PendingWayForward` today's `pendingTeardownWayForward`, the unknown kind included.
`postRemoteTeardownNotice`, the logging and the record writes through `internal/state` stay in the engine.
Every string is today's text, byte for byte (D5).

Tests, `internal/fabriccore`'s new `teardownjob_test.go`, tier0, about 0.1 seconds added to one tier0 run:
- `TestFailedTeardownSteps` takes the job-and-outcome rows of `TestNoticeRemoteTeardown` (`RemoveArchiveFailureWithWeftTip` through `CleanOutcome`) and the two namespace tests' destinations as `ArchiveTagPush` values, asserting the failures and the notice line exactly.
- `TestPendingWayForward` takes the five record-kind rows of `TestPendingTeardowns`' `ARecordWithNoLockHolderIsListedWithItsRerun`.

Engine tests:
- `TestNoticeRemoteTeardown` keeps one row that posts through the installed notifier and its `NoNotifierInstalled` subtest; the other rows are deleted, held by `TestFailedTeardownSteps`.
- `TestPendingTeardowns` keeps `AHubWithNoRecordListsNone` and the held-lock case, which pin the directory read and the shared lock probe; its way-forward rows are held by `TestPendingWayForward`.
- `TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination` stays, rewritten over `archiveTagPushOf`: its one- and two-repository rows assert the hand push the engine fills from a real store, the one fill no core row sees.
- `TestFailedRemoteSteps_DiscardTagPushNamesTheHubsArchiveNamespace` is deleted: the discard's hand push is the same `archiveTagPushOf` fill over the code store, held by the kept test, and its wording by `TestFailedTeardownSteps`.
- The remaining listed tests change only the job's type.

`internal/fabricengine/doc.go` describes the job and the records by behaviour and names no moved symbol, so it stays as is.
The file comment of `internal/fabricengine/remoteteardown.go`, which says the file holds the job, is rewritten by this card, which edits that file's members: the file holds the hold, the child's body and the notice of a failed remote step.

**ImpactSummary:** One unexported engine type and its wording helpers move to the core; every use is inside `internal/fabricengine`, and the job's JSON bytes and every printed string stay as today.
