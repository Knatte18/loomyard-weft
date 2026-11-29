# Card 10 — merge-in-rule

**Create:**
- `plan:internal/fabriccore#FieldMergeRecord` -> `const FieldMergeRecord Field = "merge_record"`
- `plan:internal/fabriccore#FieldMergeForeign` -> `const FieldMergeForeign Field = "merge_foreign"`
- `plan:internal/fabriccore#FieldMergeDirty` -> `const FieldMergeDirty Field = "merge_dirty"`
- `plan:internal/fabriccore#FieldMergeGuards` -> `const FieldMergeGuards Field = "merge_guards"`
- `plan:internal/fabriccore#FieldMergeSync` -> `const FieldMergeSync Field = "merge_sync"`
- `plan:internal/fabriccore#FieldMergeStarts` -> `const FieldMergeStarts Field = "merge_starts"`
- `plan:internal/fabriccore#FieldMergeAttempt` -> `const FieldMergeAttempt Field = "merge_attempt"`
- `plan:internal/fabriccore#FieldMergeConflicts` -> `const FieldMergeConflicts Field = "merge_conflicts"`
- `plan:internal/fabriccore#FieldMergeConclude` -> `const FieldMergeConclude Field = "merge_conclude"`
- `plan:internal/fabriccore#FieldMergeHeads` -> `const FieldMergeHeads Field = "merge_heads"`
- `plan:internal/fabriccore#ActionMergeRecordWrite` -> `const ActionMergeRecordWrite ActionKind = "merge_record_write"`
- `plan:internal/fabriccore#ActionMergeRecordDelete` -> `const ActionMergeRecordDelete ActionKind = "merge_record_delete"`
- `plan:internal/fabriccore#ActionMergeStart` -> `const ActionMergeStart ActionKind = "merge_start"`
- `plan:internal/fabriccore#ActionMergeConclude` -> `const ActionMergeConclude ActionKind = "merge_conclude"`
- `plan:internal/fabriccore#ActionMergeReset` -> `const ActionMergeReset ActionKind = "merge_reset"`
- `plan:internal/fabriccore#ActionFastForward` -> `const ActionFastForward ActionKind = "fast_forward"`
- `plan:internal/fabriccore#ActionCorrespondenceWrite` -> `const ActionCorrespondenceWrite ActionKind = "correspondence_write"`
- `plan:internal/fabriccore#ForeignProbes` -> `type ForeignProbes struct`
- `plan:internal/fabriccore#ForeignProbes.Present` -> `func (p ForeignProbes) Present() bool`
- `plan:internal/fabriccore#MergeFacts` -> `type MergeFacts struct`
- `plan:internal/fabriccore#MergeStop` -> `type MergeStop string`
- `plan:internal/fabriccore#MergeOutcome` -> `type MergeOutcome struct`
- `plan:internal/fabriccore#MergeInRule` -> `func MergeInRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#MergeRule` -> `func MergeRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#MergeVerdict` -> `func MergeVerdict(snapshot Snapshot) MergeOutcome`
- `plan:internal/fabriccore_test#TestMergeFlows` -> `func TestMergeFlows(t *testing.T)`
- `plan:internal/fabricengine#MergeSnapshotForTest` -> `func MergeSnapshotForTest(f *Fabric, verb, source string, opts fabriclayout.MergeOptions) (fabriccore.Snapshot, fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine_test#TestMerge_Snapshot` -> `func TestMerge_Snapshot(t *testing.T)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore#Action`
- `internal/fabricengine#Fabric.mergeIn`
- `internal/fabricengine#Fabric.Merge`
- `internal/fabricengine#wrapMergeSyncError`
- `internal/fabricengine#Fabric.foreignMergeStatePresent`
- `internal/fabricengine#Fabric.readForeignProbes`
- `internal/fabricengine#MidMerge`
- `internal/fabricengine_test#TestMergeInAt_MergesTheGivenTipNotTheLocalOne`
- `internal/fabricengine_test#TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt`
- `internal/fabricengine#syncedToUpstreamReason`

**Delete:**
- `internal/fabricengine#Fabric.recheckMergePreconditionsUnderLock`
- `internal/fabricengine#Fabric.syncSideBeforeMerge`
- `internal/fabricengine#Fabric.selfAbortMergeAttempt`
- `internal/fabricengine#foreignProbeReadings`
- `internal/fabricengine_test#TestMerge_BothSidesAlreadyUpToDate`
- `internal/fabricengine_test#TestMergeCrucible_DerivedAlreadyUpToDateIsReadFromTheRecord`
- `internal/fabricengine_test#TestMerge_StaleTargetSyncsBeforeMerging`

**Extends:**
- `internal/fabriccore/doc.go`
- `internal/fabricengine/doc.go`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#outcomeClassOf`
- `internal/fabricengine#acquireWeftWriteLock`
- `internal/fabricengine#finalizeMergeResult`
- `internal/fabricengine#resolveMergeGeometry`
- `internal/fabricengine#resolveMergeSources`
- `internal/fabricengine#unifyConflictPaths`
- `internal/fabricengine#Fabric.resetMergeSides`
- `internal/fabricengine#Fabric.RecordCorrespondence`
- `internal/fabricengine#Fabric.saveMergeState`
- `internal/fabricengine#Fabric.deleteMergeState`
- `internal/fabricengine#AwaitWeftLockWaitForTest`
- `internal/fabricengine_test#TestMergeIn_RecordAppearingWhileWaitingForLock_RefusesInsteadOfOverwriting`
- `internal/fabricengine_test#TestMergeIn_StartsAreReReadUnderLock`
- `internal/fabricengine_test#TestMerge_ForeignStateAppearingWhileWaitingForLock_Refuses`
- `internal/fabricengine_test#TestMerge_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt`
- `internal/fabricengine_test#TestMerge_DirtyTargetHalts`
- `internal/fabricengine_test#TestMerge_ConflictSelfAborts`
- `internal/fabricengine_test#TestMergeIn_NoWeftCounterpart_NothingMutated`
- `internal/fabricengine_test#TestMergeIn_OneSideAlreadyUpToDate_OtherMerges`
- `internal/hubforge#OpenFabric`

**Intent:** Make `MergeIn`, `MergeInAt` and `Merge` run as core rules through `runRule`.
`internal/fabriccore`'s new `mergeflow.go` answers each phase with a read request or an action list, and `MergeVerdict` decides what the verb returns.
The engine keeps the reads, the weft write lock and its hook, every error type, the mutation record and the result's envelope (D2, D3, D4, D5).

**Facts and phases (D2).** `Snapshot` gains `Merge MergeFacts`.
`MergeFacts` holds:
- the verb, the source, the told commit, squash, no-fast-forward and the message;
- the record, when one was read, and the geometry;
- the `ForeignProbes`: live merge head and conflicted paths on each side, `Present` being today's `foreignMergeStatePresent`;
- the dirty paths, the detached head and the pre-fetch sync facts;
- the source picks, with whether the told commit resolved;
- the up-to-date answer;
- the post-fetch sync facts;
- both starts and the start time;
- the attempt's outcome;
- the conflicted paths of each side;
- card 9's conclude facts of the code side;
- the heads after the conclude.

The rules ask for each field in today's order and only when today's code reads it.
`FieldMergeForeign` is read only when no record exists, and `FieldMergeDirty` under the lock only when no record and no foreign state stand.
The reader of `FieldMergeGuards` and `FieldMergeSync` runs card 9's stepped checks to read each ancestry only when they ask for it.
Their fetches stay best-effort: the reader logs a failed fetch through `logger.Warn`, as `resolveMergeSources` and `syncSideBeforeMerge` do today, and returns no field error for it, so a fetch failure records no `ReadFailure` and never becomes the verb's error.
The reader of `FieldMergeConflicts` reads the code side alone for `MergeIn`, as `mergeIn` does today, so no records-side read is added.
So no path starts more git processes than today.
`MergeInRule` reads the geometry first, as `mergeIn` resolves it today, and `MergeRule` reads none.
The pre-lock phase reads the record, the foreign probes, then the guards, the dirt and the up-to-date probe.
`MergeIn` reads the up-to-date probe before the lock and `Merge` after its sync step, as today.
`PhaseUnderLock` takes the weft write lock through `acquireWeftWriteLock`, so `AwaitWeftLockWaitForTest` still sees each wait.
Under the lock the rules re-read the record, the foreign probes and the dirt, then the starts.
`readForeignProbes` and `foreignMergeStatePresent` fill and ask `ForeignProbes`, and `MidMerge` reads the probes through it in place of the deleted `foreignProbeReadings`.
`syncedToUpstreamReason`'s doc, which says `syncSideBeforeMerge` fetches and re-decides the same predicate, names `MergeRule`'s post-fetch sync read instead.

**Action list (D3).**
- `Merge`'s sync step:
  - a behind side lists an `ActionFastForward` of the code checkout to its upstream, recording `KindRepoAdvanced` as today;
  - a diverged side stops with the not-synced reason;
  - a failed sync read or fast-forward returns `wrapMergeSyncError`'s wrapping.
- Both verbs then list an `ActionMergeRecordWrite` of the new record, its records outcome already up to date, and an `ActionMergeStart`.
  `Action` gains `Record *MergeRecord`, `NoFastForward bool` and `RecordsSHA string`, each named in its kind's comment.
  The list ends at the start, whose runner keeps the git outcome in process for the `FieldMergeAttempt` reread and records `KindMergeStaged` unless it was up to date.
- A failed start lists an `ActionMergeReset` to the code start and an `ActionMergeRecordDelete`.
  The engine logs the side and the error and returns today's "merge attempt failed" wrapping of the start runner's own error, which it keeps in process.
  A reset that fails ends the list before the delete, so the record stays and the verb returns the reset runner's own error, as `selfAbortMergeAttempt` does today; `lym fabric merge --abort` then clears it.
- Otherwise a second `ActionMergeRecordWrite` saves the outcome.
- A conflict:
  - in `MergeIn` reads the code side's conflicted paths, unifies them and ends the verb with the unified list, since code-side paths alone never make a list unmappable;
  - in `Merge` lists the reset and the delete before `*ErrMergeInRequired`.
- A clean attempt concludes.
  A code side that needs a commit reads card 9's adoption facts and either adopts or lists an `ActionMergeConclude`, whose runner returns `*ErrMergeIncomplete` on a failed commit or head read, as today.
  The next `ActionMergeRecordWrite` carries the committed SHA in `Ref`, and its runner records `KindMergeCommitted` after the save, as today's code does for both arms.
  Then the rule reads the heads and lists an `ActionCorrespondenceWrite` and an `ActionMergeRecordDelete`.
- The reset runs `resetMergeSides` through `destroy.go`, which records its `KindWorktreeReset`.
  Every runner records exactly today's `Mutations` entries (D4).
- `concludeMergeSides` stays for `MergeContinue` until card 11.

**Verdict.** `MergeVerdict` gives the verb's stop and result fields from the snapshot.
The stops are foreign state, a guard with its sorted reasons and dirty paths, merge-in required, or none.
The result fields are the conflicts, and up to date and committed from the record's own checks.
The engine maps each stop to today's error: `*ErrForeignMergeState`, `*MergeGuardError` through `newMergeGuardError` and `withDirt`, and `*ErrMergeInRequired` with its source.
When a list ends on any other failed action, the verb returns that runner's own error, as part 3 does.
`finalizeMergeResult` still stamps every return.

Tests:
- `TestMergeFlows`, `internal/fabriccore`'s new `mergeflow_test.go`, tier0, about 0.2 seconds added to one tier0 run, walks both rules over made-up snapshots. Its rows include:
  - each refusal, and the foreign probes read only with no record;
  - aggregated reasons, with dirt;
  - the told commit's not-found reason;
  - a source with no records counterpart merging with no reason;
  - the up-to-date stop before the lock and, for `Merge`, after the sync;
  - each under-lock recheck;
  - the sync's three answers;
  - the start's no-fast-forward flag set only when no-fast-forward is asked and squash is not, with a row for each of the four combinations;
  - a failed start's reset, and a reset that fails, which ends the list with no record delete;
  - the conflict answers of each verb, `MergeIn`'s row asserting only its unified list and `Merge`'s the reset and the delete before merge-in required;
  - the conclude and the adoption, with the committed SHA on the record write;
  - the correspondence before the delete;
  - the verdict's up to date and committed from the record, both sides up to date included.
- `TestMerge_Snapshot`, tier1, is the merge flow's seam test (D6).
  On hubforge pairs it runs `MergeIn` on a clean non-fast-forward source, `MergeIn` on a conflicting one, and `Merge` into a target behind an upstream it has not fetched, each through `MergeSnapshotForTest`.
  For each it asserts the phases read and their facts, the end state, and the exact `Mutations` entries, which shows each verb's printed `mutations` array unchanged (D4, D5); the `Merge` row's entries hold the sync's `KindRepoAdvanced`.
  A fourth row runs `MergeIn` of a local source with the code store's origin URL pointed at a missing path, and asserts the merge lands with the fetch failure only logged.
- `TestMergeInAt_MergesTheGivenTipNotTheLocalOne`'s `TipBehindLocalBranch` subtest also asserts the exact `Mutations` entries of `MergeInAt`.

The kept engine tests guard what only git or the lock shows:
- the five lock-wait tests, the interleavings D4 keeps in the engine;
  the comment of `TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt` names the core rule's under-lock recheck of the dirt and the failed start's reset action in place of the two deleted functions;
- `TestMerge_DirtyTargetHalts`, which shows records-side dirt never halts;
- `TestMerge_ConflictSelfAborts`;
- `TestMergeIn_NoWeftCounterpart_NothingMutated`, the one test of the reader's best-effort records resolution leaving an empty records source with no refusal;
- `TestMergeIn_OneSideAlreadyUpToDate_OtherMerges`, the one git test of a fast-forwarded `MergeIn`: no conclude commit and the correspondence recorded with the records side unmoved.
`TestMergeContinue_ConcludeFailureThenRetryConcludes`, the conclude runner's failure, stays for card 11.

Deleted, with what holds each:
- `TestMerge_BothSidesAlreadyUpToDate` by `TestMergeFlows`' up-to-date rows.
- `TestMergeCrucible_DerivedAlreadyUpToDateIsReadFromTheRecord` by `TestMergeFlows`' verdict rows.
- `TestMerge_StaleTargetSyncsBeforeMerging` by `TestMerge_Snapshot`'s `Merge` row, the same sync and fast-forward over git with its exact mutations.

`internal/fabricengine/doc.go`'s merge surface gains that the merge verbs' refusals and action lists are `fabriccore.MergeInRule` and `fabriccore.MergeRule`; `internal/fabriccore/doc.go` gains the merge flows' paragraph.

**ImpactSummary:** `MergeIn`, `MergeInAt` and `Merge` keep their signatures, errors, results and mutations. The change sits inside `internal/fabricengine`'s merge files and the core, so `mergeresolve`, `fabriccli` and `landingshed` are unaffected.
