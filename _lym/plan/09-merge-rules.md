# Card 9 — merge-rules

**Create:**
- `plan:internal/fabriccore#MergeReasonAlreadyInProgress` -> `const MergeReasonAlreadyInProgress = "merge already in progress"`
- `plan:internal/fabriccore#MergeReasonUnresolvedConflicts` -> `const MergeReasonUnresolvedConflicts = "unresolved conflicts remain"`
- `plan:internal/fabriccore#MergeReasonWorktreeDirty` -> `const MergeReasonWorktreeDirty = "worktree dirty"`
- `plan:internal/fabriccore#MergeReasonNotSynced` -> `const MergeReasonNotSynced = "branch not synced to upstream"`
- `plan:internal/fabriccore#MergeReasonSourceNotFound` -> `const MergeReasonSourceNotFound = "source branch not found"`
- `plan:internal/fabriccore#MergeReasonNotFabricManaged` -> `const MergeReasonNotFabricManaged = "source branch is not fabric-managed"`
- `plan:internal/fabriccore#MergeReasonDetachedHead` -> `const MergeReasonDetachedHead = "checkout is not on a branch"`
- `plan:internal/fabriccore#MergeReasonAttemptIncomplete` -> `const MergeReasonAttemptIncomplete = "merge attempt did not reach both sides"`
- `plan:internal/fabriccore#MergeReasonConcludeLanded` -> `const MergeReasonConcludeLanded = "merge conclude already landed"`
- `plan:internal/fabriccore#MergeReasonRecordedMergeGone` -> `const MergeReasonRecordedMergeGone = "checkout no longer carries the recorded merge"`
- `plan:internal/fabriccore#MergeGuardReasons` -> `func MergeGuardReasons(reasons []string) []string`
- `plan:internal/fabriccore#MergeRecord` -> `type MergeRecord struct`
- `plan:internal/fabriccore#MergeRecord.LandedConcludeCommit` -> `func (r MergeRecord) LandedConcludeCommit() bool`
- `plan:internal/fabriccore#MergeRecord.BothSidesAlreadyUpToDate` -> `func (r MergeRecord) BothSidesAlreadyUpToDate() bool`
- `plan:internal/fabriccore#MergeAttemptIncomplete` -> `func MergeAttemptIncomplete(record MergeRecord) bool`
- `plan:internal/fabriccore#MergeOutcomeStaged` -> `const MergeOutcomeStaged = "staged"`
- `plan:internal/fabriccore#MergeOutcomeConflicted` -> `const MergeOutcomeConflicted = "conflicted"`
- `plan:internal/fabriccore#MergeOutcomeFastForwarded` -> `const MergeOutcomeFastForwarded = "fast_forwarded"`
- `plan:internal/fabriccore#MergeOutcomeAlreadyUpToDate` -> `const MergeOutcomeAlreadyUpToDate = "up_to_date"`
- `plan:internal/fabriccore#MergeAsk` -> `type MergeAsk string`
- `plan:internal/fabriccore#MergeSourceFacts` -> `type MergeSourceFacts struct`
- `plan:internal/fabriccore#PickMergeSource` -> `func PickMergeSource(facts MergeSourceFacts) (sha string, found bool, ask MergeAsk)`
- `plan:internal/fabriccore#SyncFacts` -> `type SyncFacts struct`
- `plan:internal/fabriccore#SyncClass` -> `type SyncClass string`
- `plan:internal/fabriccore#JudgeSync` -> `func JudgeSync(facts SyncFacts) (class SyncClass, ask MergeAsk)`
- `plan:internal/fabriccore#ConcludeSideFacts` -> `type ConcludeSideFacts struct`
- `plan:internal/fabriccore#ConcludeMayHaveLanded` -> `func ConcludeMayHaveLanded(facts ConcludeSideFacts) (landed bool, ask MergeAsk)`
- `plan:internal/fabriccore#JudgeRecordedMergeGone` -> `func JudgeRecordedMergeGone(facts ConcludeSideFacts) (gone bool, ask MergeAsk)`
- `plan:internal/fabriccore#JudgeConcludeAdoption` -> `func JudgeConcludeAdoption(facts ConcludeSideFacts) (sha string, adopt bool, ask MergeAsk)`
- `plan:internal/fabriccore#UnifyConflictPaths` -> `func UnifyConflictPaths(code, records []string, anchorRel string, names []string, separator rune) (unified []string, unmappable bool)`
- `plan:internal/fabriccore#ConflictPathVisible` -> `func ConflictPathVisible(path, anchorRel string, names []string, separator rune) bool`
- `plan:internal/fabriccore_test#TestMergeReasons` -> `func TestMergeReasons(t *testing.T)`
- `plan:internal/fabriccore_test#TestMergeRecord` -> `func TestMergeRecord(t *testing.T)`
- `plan:internal/fabriccore_test#TestMergeSourceAndSync` -> `func TestMergeSourceAndSync(t *testing.T)`
- `plan:internal/fabriccore_test#TestConcludeRules` -> `func TestConcludeRules(t *testing.T)`
- `plan:internal/fabriccore_test#TestUnifyConflictPaths` -> `func TestUnifyConflictPaths(t *testing.T)`

**Delete:**
- `internal/fabricengine#mergeReasonAlreadyInProgress`
- `internal/fabricengine#mergeReasonUnresolvedConflicts`
- `internal/fabricengine#mergeReasonWorktreeDirty`
- `internal/fabricengine#mergeReasonNotSynced`
- `internal/fabricengine#mergeReasonSourceNotFound`
- `internal/fabricengine#mergeReasonNotFabricManaged`
- `internal/fabricengine#mergeReasonDetachedHead`
- `internal/fabricengine#mergeReasonAttemptIncomplete`
- `internal/fabricengine#mergeReasonConcludeLanded`
- `internal/fabricengine#mergeReasonRecordedMergeGone`
- `internal/fabricengine#mergeState`
- `internal/fabricengine#mergeState.landedConcludeCommit`
- `internal/fabricengine#mergeState.bothSidesAlreadyUpToDate`
- `internal/fabricengine#mergeOutcomeStaged`
- `internal/fabricengine#mergeOutcomeConflicted`
- `internal/fabricengine#mergeOutcomeFastForwarded`
- `internal/fabricengine#mergeOutcomeAlreadyUpToDate`
- `internal/fabricengine#weftPathVisible`
- `internal/fabricengine#weftPathVisibleWithSeparator`
- `internal/fabricengine#TestMergeErrors_NewMergeGuardErrorSortsAndDeduplicates`
- `internal/fabricengine#TestMergeState_LandedConcludeCommit`
- `internal/fabricengine#TestMergeState_BothSidesAlreadyUpToDate`
- `internal/fabricengine#TestMergePaths_UnifyConflictPaths`
- `internal/fabricengine#TestMergePaths_WeftPathVisibleAcrossSeparators`
- `internal/fabricengine#TestMergeVocabulary_GuardReasonSetMatchesConstBlock`
- `internal/fabricengine#mergeReasonHomeFile`
- `internal/fabricengine#mergeReasonConstDecl`
- `internal/fabricengine#mergeReasonConstsFromSource`
- `internal/fabricengine#collectMergeReasonConsts`
- `internal/fabricengine#mergeVocabScanMinFiles`
- `internal/fabricengine_test#TestMergeIn_Freshness_LocalBehindRemote`
- `internal/fabricengine_test#TestMergeContinue_OctopusMergeCarryingTheSource_IsNeverAdopted`
- `internal/fabricengine_test#TestMergeContinue_SquashConcludeLandedByHand_IsNeverAdopted`
- `internal/fabricengine_test#TestMergeCrucible_AbortRefusesOnTheRecordedConcludeSHAAlone`
- `internal/fabricengine_test#rootCommitForTest`
- `internal/fabricengine_test#commitParentsForTest`

**Edit:**
- `internal/fabricengine#newMergeGuardError`
- `internal/fabricengine#MergeGuardError.WorktreeDirty`
- `internal/fabricengine#MergeGuardError.AlreadyInProgress`
- `internal/fabricengine#MergeGuardError.NotSynced`
- `internal/fabricengine#MergeGuardError.DetachedHead`
- `internal/fabricengine#mergeOutcomeString`
- `internal/fabricengine#Fabric.loadMergeState` -> `func (f *Fabric) loadMergeState() (*fabriccore.MergeRecord, error)`
- `internal/fabricengine#Fabric.saveMergeState` -> `func (f *Fabric) saveMergeState(st *fabriccore.MergeRecord) error`
- `internal/fabricengine#Fabric.mergeRecordExists`
- `internal/fabricengine#LoadMergeStateForTest`
- `internal/fabricengine#SaveMergeStateForTest`
- `internal/fabricengine#MergeStateForTest`
- `internal/fabricengine#mergeSourceInFlight`
- `internal/fabricengine#concludeMergeSides` -> `func concludeMergeSides(f *Fabric, rec *Mutations, st *fabriccore.MergeRecord, msg string) error`
- `internal/fabricengine#concludeLandedReason` -> `func concludeLandedReason(f *Fabric, st *fabriccore.MergeRecord) ([]string, error)`
- `internal/fabricengine#recordedMergeGoneReason` -> `func recordedMergeGoneReason(f *Fabric, st *fabriccore.MergeRecord) ([]string, error)`
- `internal/fabricengine#mergeAttemptIncompleteReason` -> `func mergeAttemptIncompleteReason(st *fabriccore.MergeRecord) []string`
- `internal/fabricengine#Fabric.selfAbortMergeAttempt` -> `func (f *Fabric) selfAbortMergeAttempt(rec *Mutations, st *fabriccore.MergeRecord, side string, mergeErr error) error`
- `internal/fabricengine#Fabric.recheckMergePreconditionsUnderLock`
- `internal/fabricengine#Fabric.mergeIn`
- `internal/fabricengine#Fabric.Merge`
- `internal/fabricengine#Fabric.MergeContinue`
- `internal/fabricengine#Fabric.MergeAbort`
- `internal/fabricengine#MidMerge`
- `internal/fabricengine#resolveMergeSources`
- `internal/fabricengine#pickMergeSourceSHA`
- `internal/fabricengine#pairDirtyReason`
- `internal/fabricengine#detachedHeadReason`
- `internal/fabricengine#mergeInProgressReason`
- `internal/fabricengine#syncedToUpstreamReason`
- `internal/fabricengine#sideNotSyncedToUpstream`
- `internal/fabricengine#Fabric.syncSideBeforeMerge`
- `internal/fabricengine#sideRecordedMergeGone`
- `internal/fabricengine#sideConcludeMayHaveLanded`
- `internal/fabricengine#sideConcludeAlreadyLanded`
- `internal/fabricengine#unifyConflictPaths`
- `internal/fabricengine#Fabric.resetMergeSides`
- `internal/fabricengine#MergeStateForTest.toMergeState` -> `func (m MergeStateForTest) toMergeState() *fabriccore.MergeRecord`
- `internal/fabricengine#fromMergeState` -> `func fromMergeState(st *fabriccore.MergeRecord) (MergeStateForTest, bool)`
- `internal/fabricengine_test#TestMergeState_Record`
- `internal/fabricengine#TestMergeGuardError_WorktreeDirty`
- `internal/fabricengine#TestMergePaths_WeftPathVisibleUsesTheOSSeparator`
- `internal/fabricengine#TestMergeVocabulary_ErrorsAreSideFree`
- `internal/fabricengine#TestMergeVocabulary_GuardReasonSetIsClosedAndSideFree`
- `internal/fabricengine#pinnedMergeReasons`
- `internal/fabricengine_test#readMergeRecordWarpStart`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#MergeGuardError`
- `internal/fabricengine#MergeGuardError.withDirt`
- `internal/fabricengine#Fabric.MoveCodeTo`
- `internal/fabricengine#assertNoVocabularyLeak`
- `internal/fabricengine_test#TestMergeIn_Freshness_SourceOnlyRemote`
- `internal/fabricengine_test#TestMerge_UnfetchedDivergedTargetRefuses`
- `internal/fabricengine_test#TestMerge_DivergedTargetRefuses`
- `internal/fabricengine_test#TestMerge_FetchedBehindTargetIsSyncedNotRefused`
- `internal/fabricengine_test#TestMergeContinue_StagedContentWithNoLiveMergeAtConcludeTime_IsNeverCommitted`
- `internal/fabricengine_test#TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`
- `internal/fabricengine_test#TestMergeCrucible_DetachedHeadRefused`

**Intent:** Move the merge's pure rules into `internal/fabriccore`'s new `merge.go`.
The rules are the closed guard-reason set and its sorted, deduplicated aggregation, the merge record and its outcome strings, the freshness pick, the upstream-sync classification, the conclude checks and the conflict-path mapping.
The engine keeps today's flow and every git read, asking the core at each decision; cards 10 and 11 turn the flows into action lists (D2, D3, D5, D9).

**Reasons.** The reason constants keep today's strings, and the core's `mergereasons.go` is their one home.
`MergeGuardReasons` sorts and deduplicates, never returning nil.
`newMergeGuardError` keeps its signature and builds `*MergeGuardError` from it, so `Fabric.MoveCodeTo` and every caller matching the type see no change.
The four reason accessors compare against the core constants.

**Record.** `MergeRecord` is today's `mergeState` with every field and JSON tag, so the record file keeps its bytes in both directions.
`LandedConcludeCommit`, `BothSidesAlreadyUpToDate` and `MergeAttemptIncomplete` are today's three checks.
`mergeOutcomeString` maps `gitrepo.MergeOutcome` to the core's outcome strings; the `gitrepo` type stays in the engine.
`loadMergeState`, `saveMergeState`, `mergeSourceInFlight`, `MidMerge` and the export-test conversions read and write `fabriccore.MergeRecord`.
`Fabric.resetMergeSides`'s comment, which names `mergeState.WeftStart`, names the record's field instead.

**Stepped checks.** Each check answers or names the one read it needs next as a `MergeAsk`, in today's order, so no path starts more git processes:
- `PickMergeSource` asks for the ancestry only when both refs resolved and differ, and a failed ancestry read picks the local tip, as today.
- `JudgeSync` classifies a side as no upstream, equal, behind, ahead or diverged.
  `SyncFacts` names whether the read is the pre-fetch guard or the post-fetch sync step.
  It asks the two ancestries in that read's own order: upstream-in-head first before the fetch, head-in-upstream first after it.
- `ConcludeMayHaveLanded`, `JudgeRecordedMergeGone` and `JudgeConcludeAdoption` are today's three side checks over `ConcludeSideFacts`.
  The facts are the recorded committed SHA, outcome, start and source, squash, and the head, merge heads, merge-head presence, source ancestry, tracked dirtiness and head parents once read.
  The adoption is exact on the two parents' order and count.

**Paths.** `UnifyConflictPaths` and `ConflictPathVisible` are today's mapping, taking the separator as an argument, since the core imports no `os`.
The engine's `unifyConflictPaths` keeps its signature and passes `os.PathSeparator`, so its three callers are unchanged.

`MergeGuardError`, its accessors and the merge error types stay in the engine, since callers in `landingshed`, `hubreconcile` and `mergeresolve` match them with `errors.As`.
Every string stays (D5).

**Comments that name what moves.**
The card rewrites each comment its change makes wrong, in the members it edits:
- `mergeerrors.go`'s file comment and the comment above the reason constants, which name the set's home and its engine scan, now say the closed set lives in `internal/fabriccore` and is pinned by `TestMergeReasons`;
- `resolveMergeSources`' doc, which says the not-fabric-managed constant stays for `mergevocab_test.go`'s pin, names `TestMergeReasons`;
- the `//testtiming:keep` reason above `TestMergePaths_WeftPathVisibleUsesTheOSSeparator` and its failure text name the call to the core's `UnifyConflictPaths`;
- `MergeStateForTest`'s and `SaveMergeStateForTest`'s docs name `fabriccore.MergeRecord`;
- `readMergeRecordWarpStart`'s comment names `fabriccore.MergeRecord`'s up-to-date check.

Tests, `internal/fabriccore`'s new `merge_test.go`, tier0, about 0.3 seconds added to one tier0 run:
- `TestMergeReasons` takes the rows of the deleted dedup test.
  It parses `internal/fabriccore`'s production files and fails unless the `MergeReason*` constants equal a hand-pinned set of literal strings and live only in `mergereasons.go`, which the deleted scan pinned for the engine.
  It reads only its own package directory, so it carries no `//lym:guard` (`PATTERN-test-speed`).
- `TestMergeRecord` takes both deleted record tables, with rows for the attempt-incomplete check.
- `TestMergeSourceAndSync` covers each freshness case, the failed ancestry, and each sync class in both read orders with their asks.
- `TestConcludeRules` covers each check's answers and asks.
  It includes the octopus, the squash and the source in the wrong position for the adoption, and a live unrelated merge and staged content with no merge for the recorded-merge check.
- `TestUnifyConflictPaths` takes both deleted path tables.

Kept and deleted engine tests:
- `TestMergeGuardError_WorktreeDirty` and `TestMergeVocabulary_ErrorsAreSideFree` use the core constants.
- `pinnedMergeReasons` becomes the list of the core's ten `MergeReason*` constants, which `TestMergeVocabulary_ErrorsAreSideFree` and `TestMergeVocabulary_GuardReasonSetIsClosedAndSideFree` iterate.
  The closed-set test keeps its side-free and separator checks there, beside `assertSideFree` and `assertNoVocabularyLeak`, the engine test helpers it runs on.
- `TestMergeState_Record`, which carries `//lym:seam internal/fabricengine#MergeStateForTest`, keeps its round trip over every field, now through `fabriccore.MergeRecord`.
- `TestMergePaths_WeftPathVisibleUsesTheOSSeparator` asserts the literal `os.PathSeparator` argument in `unifyConflictPaths`' call to the core.
- Deleted, each held by the core table named:
  - `TestMergeIn_Freshness_LocalBehindRemote` by `TestMergeSourceAndSync`, with `TestMergeIn_Freshness_SourceOnlyRemote` kept for the fetch and the remote-tracking read.
  - `TestMergeContinue_OctopusMergeCarryingTheSource_IsNeverAdopted` and `TestMergeContinue_SquashConcludeLandedByHand_IsNeverAdopted` by `TestConcludeRules`.
    `TestMergeContinue_InvisibleLandedConclude_AdoptsInsteadOfSticking` is kept for the adoption over git.
  - `TestMergeCrucible_AbortRefusesOnTheRecordedConcludeSHAAlone` by `TestConcludeRules`, with `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded` kept.
  - The deleted helpers were used only by the deleted tests.
- Kept, each for a read only git shows:
  - `TestMergeCrucible_DetachedHeadRefused`, the one git test of the detached-head read.
  - `TestMergeContinue_DifferentMergeLiveAtConcludeTime_IsNeverCommitted`, the merge-heads read, and `TestMergeContinue_StagedContentWithNoLiveMergeAtConcludeTime_IsNeverCommitted`, the one test of the tracked-dirtiness read behind the recorded-merge check.
  - `TestMerge_DivergedTargetRefuses` and `TestMerge_FetchedBehindTargetIsSyncedNotRefused`, the two tests of the pre-fetch sync read: a fetched divergence refused before the lock with no mutation, and a fetched behind side passed.
    `TestMerge_UnfetchedDivergedTargetRefuses` holds the post-fetch refusal.
- `TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides` stays until card 11, which deletes it once its flow row holds `MergeContinue`'s wiring of the check.

**ImpactSummary:** The engine's merge files change throughout but keep every exported signature, error type and string; outside fabric nothing changes, and the record file keeps its bytes.
