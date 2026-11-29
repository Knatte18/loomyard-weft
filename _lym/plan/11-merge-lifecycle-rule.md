# Card 11 — merge-lifecycle-rule

**Create:**
- `plan:internal/fabriccore#ActionStageResolved` -> `const ActionStageResolved ActionKind = "stage_resolved"`
- `plan:internal/fabriccore#ActionStageTracked` -> `const ActionStageTracked ActionKind = "stage_tracked"`
- `plan:internal/fabriccore#MergeContinueRule` -> `func MergeContinueRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#MergeAbortRule` -> `func MergeAbortRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#MergeStageResolvedRule` -> `func MergeStageResolvedRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#MergeStageTrackedRule` -> `func MergeStageTrackedRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#NotConflictedText` -> `func NotConflictedText(path string) string`
- `plan:internal/fabriccore#JudgeMidMerge` -> `func JudgeMidMerge(record *MergeRecord, probes ForeignProbes, unified []string, unmappable bool) (fabriclayout.MidMergeState, bool)`
- `plan:internal/fabriccore#RecordsMidMerge` -> `func RecordsMidMerge(mergeHead bool, conflicted []string) bool`
- `plan:internal/fabriccore_test#TestMergeLifecycleFlows` -> `func TestMergeLifecycleFlows(t *testing.T)`
- `plan:internal/fabriccore_test#TestJudgeMidMerge` -> `func TestJudgeMidMerge(t *testing.T)`
- `plan:internal/fabricengine#MergeLifecycleSnapshotForTest` -> `func MergeLifecycleSnapshotForTest(f *Fabric, verb, msg string, paths []string) (fabriccore.Snapshot, error)`
- `plan:internal/fabricengine_test#TestMergeLifecycle_Snapshot` -> `func TestMergeLifecycle_Snapshot(t *testing.T)`

**Edit:**
- `plan:internal/fabriccore#MergeFacts`
- `plan:internal/fabriccore#MergeVerdict`
- `plan:internal/fabriccore#MergeRecord`
- `internal/fabricengine#Fabric.MergeContinue`
- `internal/fabricengine#Fabric.MergeAbort`
- `internal/fabricengine#Fabric.MergeStageResolved`
- `internal/fabricengine#Fabric.MergeStageTracked`
- `internal/fabricengine#MidMerge`
- `internal/fabricengine#MergeStateActive`
- `internal/fabricengine#Fabric.MergeBlocked`
- `internal/fabricengine#Fabric.unifiedRemainingConflicts`
- `internal/fabricengine_test#TestMergeCrucible_ConflictsIsEmptyNeverNil`
- `internal/fabricengine_test#TestMergeContinue_ConcludeFailureThenRetryConcludes`
- `internal/fabricengine_test#TestMergeContinue_InvisibleLandedConclude_AdoptsInsteadOfSticking`
- `internal/fabricengine_test#TestMergeContinue_DifferentMergeLiveAtConcludeTime_IsNeverCommitted`
- `internal/fabricengine_test#mergeHeadPresentInCheckout`
- `internal/fabricengine_test#TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`
- `internal/fabricengine/doc.go`

**Delete:**
- `internal/fabricengine#concludeMergeSides`
- `internal/fabricengine#concludeLandedReason`
- `internal/fabricengine#recordedMergeGoneReason`
- `internal/fabricengine#mergeAttemptIncompleteReason`
- `internal/fabricengine#Fabric.mergeStateOrForeignErr`
- `internal/fabricengine_test#TestMergeContinue_UnresolvedConflictsRefuse`
- `internal/fabricengine_test#TestMergeStageResolved_EmptyPathsIsNoOp`
- `internal/fabricengine_test#TestMergeStageTracked_NoMergeInProgressRefuses`
- `internal/fabricengine_test#TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `plan:internal/fabriccore#MergeInRule`
- `plan:internal/fabriccore#JudgeRecordedMergeGone`
- `plan:internal/fabriccore#ConcludeMayHaveLanded`
- `plan:internal/fabriccore#JudgeConcludeAdoption`
- `internal/fabricengine#runRule`
- `internal/fabricengine#acquireWeftWriteLock`
- `internal/fabricengine#finalizeMergeResult`
- `internal/fabricengine#resolveMergeGeometry`
- `internal/fabricengine#unifyConflictPaths`
- `internal/fabricengine#Fabric.MergeInProgress`
- `internal/fabricengine#Fabric.MergeUntrackedFiles`
- `plan:internal/fabricengine#MergeSnapshotForTest`
- `internal/fabricengine_test#TestMergeAbort_ConcludeLandingWhileWaitingForLock_RefusesInsteadOfResetting`
- `internal/fabricengine_test#TestMergeVerbs_ForeignMergeState_EverySideAndShapeRefuses`
- `internal/fabricengine_test#TestMergeStageTracked_EditLandsInMergeCommitAndUntrackedIsListed`
- `internal/fabricengine_test#TestMidMerge_FabricParkedWithConflicts_Parked`
- `internal/fabricengine_test#TestMidMerge_ForeignState_EverySideAndShape`
- `internal/fabricengine_test#TestMidMerge_UnopenablePair_Errors`
- `internal/fabricengine_test#TestMidMerge_CleanPair_None`
- `internal/fabricengine_test#TestMergeStageResolved_PathNotConflictedOnEitherSide`
- `internal/fabricengine_test#TestMergeStateActive`
- `internal/fabricengine_test#TestMergeSiblings_Dispositions`

**Intent:** Make `MergeContinue`, `MergeAbort`, `MergeStageResolved` and `MergeStageTracked` run as core rules through `runRule`, beside card 10's, in `internal/fabriccore`'s `mergeflow.go`.
Move the answers of `MidMerge`, `MergeStateActive` and `MergeBlocked` into the core as plain-fact rules (D2, D3, D5).

**Phases.**
`MergeContinue` and `MergeAbort` start in `PhaseUnderLock`, taking the weft write lock before reading the record, as today.
Each then reads in today's order:
- `MergeContinue` reads the record, then the foreign probes only with no record.
  With a record it reads both sides' conflicted paths, and the geometry only when a conflict stands, for the still-conflicted list.
  It then reads card 9's recorded-merge facts as `JudgeRecordedMergeGone` asks.
- `MergeAbort` reads the record, then the foreign probes only with no record, then each side's conclude facts as `ConcludeMayHaveLanded` asks, code side then records side.
  `MergeFacts` gains the records side's conclude facts and the paths a staging call names.
- `MergeStageResolved` answers nothing for no paths.
  Otherwise it reads the record, the foreign probes only with no record, then both sides' conflicted paths.
- `MergeStageTracked` reads the record, then the foreign probes only with no record.
No path starts more git processes than today.

**Actions and verdicts.**
- `MergeContinue` stops with the aggregated reasons when conflicts remain, the attempt is incomplete or the recorded merge is gone.
  The still-conflicted list rides in the result's conflicts.
  A geometry that cannot be read, or an unmappable path, still yields no list and is logged, as today.
  Otherwise it runs the same conclude actions as card 10's clean attempt, `MergeInRule`'s conclude being shared by both rules, then the correspondence and the delete.
- `MergeAbort` stops with the conclude-landed reason, or lists an `ActionMergeReset` to the code start and an `ActionMergeRecordDelete`.
- `MergeStageResolved` partitions the paths before staging anything.
  A path neither side lists ends the verb with `NotConflictedText`, today's text after its `fabricengine:` prefix.
  Otherwise it lists an `ActionStageResolved` of the code side's batch, then of the records side's, each recording `KindMergeResolvedStaged` on its checkout as today.
- `MergeStageTracked` lists one `ActionStageTracked` of the code side, recording `KindMergeTrackedStaged`.
- With no record, `MergeContinue`, `MergeAbort` and `MergeStageTracked` stop with foreign state or no merge in progress, which the engine maps to `*ErrForeignMergeState` and `*ErrNoMergeInProgress` as `mergeStateOrForeignErr` did.
  `MergeStageResolved` with no record stops only on foreign state, as today; otherwise it reads both sides' conflicted paths, finds none, and ends with `NotConflictedText` for the first path, as today's partition does.

`MergeVerdict` gains these stops.
`concludeMergeSides`, the three reason wrappers and `mergeStateOrForeignErr` go, since no caller is left.
`fabriccore.MergeRecord`'s field comments, which card 9 carries over and which name `mergeAttemptIncompleteReason` and `concludeMergeSides`, name `MergeContinueRule`'s attempt-incomplete reason and the conclude actions of the core's rule instead.

**Plain-fact rules.**
- `JudgeMidMerge` gives today's `MidMergeState` from the record, the probes and the unified paths, and false for an unmappable path, which `MidMerge` turns into today's error with both lists.
  `MidMerge` reads the geometry only when a conflict stands, as today.
- `RecordsMidMerge` is today's records-only answer of `MergeStateActive`.
- `MergeBlocked` asks the record and then `ForeignProbes.Present`.

Every error and string stays (D5).

Tests:
- `TestMergeLifecycleFlows`, `internal/fabriccore`'s `mergeflow_test.go`, tier0, about 0.2 seconds added to one tier0 run. Its rows cover each verb's:
  - no-record answers;
  - continue reasons, among them unresolved conflicts with and without a still-conflicted list;
  - conclude and adoption;
  - abort on each side's landed conclude;
  - the attempt-incomplete reason, which holds `MergeContinue`'s wiring of card 9's check;
  - `MergeAbort` over a record whose records outcome is empty and whose code side is staged at its start, listing the `ActionMergeReset` to the code start and the `ActionMergeRecordDelete`;
  - staging: empty paths, a stray path's text, a path with no record and no foreign state ending with that text, both batches in side order, and a tracked staging.
- `TestJudgeMidMerge`, tier0, in the same file, about 0.05 seconds:
  - a clean pair;
  - a parked record with its identity;
  - foreign state of each probe;
  - the unmappable answer;
  - `RecordsMidMerge`'s rows.
- `TestMergeLifecycle_Snapshot`, tier1, is the lifecycle flow's seam test (D6).
  On a hubforge pair with a conflicted `MergeIn`, it stages the resolution and the tracked edit and continues, and on a second pair it aborts, each through `MergeLifecycleSnapshotForTest`.
  It asserts the phases read, the end state and the exact `Mutations` entries of each verb (D4, D5).
- `TestMergeCrucible_ConflictsIsEmptyNeverNil` keeps its subtests, which pin the envelope over real calls.

The kept engine tests guard reads and interleavings: the abort's lock wait, the foreign-state table over every side and shape, the tracked edit landing in the merge commit, `MidMerge`'s parked, foreign and unopenable rows, `TestMergeStateActive`'s probe readings and the sibling dispositions.
`TestMidMerge_CleanPair_None` stays, the one test of `MergeBlocked` reading false on a clean pair.
`TestMergeStageResolved_PathNotConflictedOnEitherSide` stays, the one engine test of the `fabricengine:`-prefixed error naming the path.
The comments of `TestMergeContinue_ConcludeFailureThenRetryConcludes`, `TestMergeContinue_InvisibleLandedConclude_AdoptsInsteadOfSticking`, `TestMergeContinue_DifferentMergeLiveAtConcludeTime_IsNeverCommitted`, `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded` and `mergeHeadPresentInCheckout` that name `concludeMergeSides` name the conclude actions of the core's rule instead.

Deleted, with what holds each:
- `TestMergeContinue_UnresolvedConflictsRefuse` by `TestMergeLifecycleFlows`' unresolved row.
- `TestMergeStageResolved_EmptyPathsIsNoOp` by its staging rows.
- `TestMergeStageTracked_NoMergeInProgressRefuses` by its no-record rows.
- `TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides` by its attempt-incomplete row, its row of `MergeAbort` over a record whose records outcome is empty, and `TestMergeState_ResetMergeSides`, the abort's reset over git.

`internal/fabricengine/doc.go`'s merge surface gains that the lifecycle verbs' rules are the core's, beside the merge-surface paragraph card 10 adds.
Its sentence naming `recordedMergeGoneReason` names the core's `fabriccore.JudgeRecordedMergeGone` instead.
`internal/fabriccore/doc.go` gains the lifecycle verbs' paragraph.

**ImpactSummary:** The lifecycle verbs and probes keep their signatures, errors, results and mutations, and `mergeresolve`, `fabriccli`, `loomcli`, `landingshed`, `battencli` and `tendercli` are unaffected.
