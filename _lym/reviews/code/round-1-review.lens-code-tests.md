```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests.** For each behaviour the diff changes, I looked for a test that would fail if that behaviour broke.

**Behaviour → test that pins it**

- **Finalize narrowing of the ended set** (`withoutFinalizeEntered`, which now runs `NextFinalizeRead` and `LiveEnded`):
  - The core's rows are in `internal/fabriccore/replay_test.go:192-196` (`ThePairsStatusIsAsked`, `APairAtFinalizeAsksItsParent`, `ARunNotYetEnteredAsksThePrime`, `AParentWithoutTheWorkAsksThePrime`, `AHandedOverRunAloneIsNotNarrowed`) and `internal/fabriccore/endedrun_test.go:110` (`TestFinalizeEntered`).
  - The engine path runs through reconcile: `internal/fabricengine/originreconcile_integration_test.go` writes run status at :199 through `RunStatusFileForTest`, and `TestReconcileOrigin_Judge` is at :209.
- **`runReplay` taking `fabriccore.NarrowedSlugs`:** the replay tests reached through `ReplayWeftForTest`, `ReplayBoltForTest` and `ReplaySnapshotForTest` (`export_test.go:1110-1130`), plus the core rows above.
- **`teardownLockOwedError` moved onto `recordOwedRecordsPushOnBranch`:** `pushanchored_integration_test.go:974` checks the class and :993-995 checks the record and that `Runs` holds the pair's slug. The engine test file `pushowed_test.go` also covers it.
- **`IsPushRejected` replaced by `errors.Is(err, gitrepo.ErrPushRejected)`:** `pushanchored_integration_test.go:92,249,284,420,574` and `pushclasses_integration_test.go:301`.
- **`OriginCodeTip` and `OriginRunStatus` on the shared `originRecordsTip`:** `codetip_integration_test.go:18` (`TestOriginCodeTip`). I found no direct test of `OriginRunRecordsFile`, `OriginParentRunStatus` or `OriginBattenStatus` in my searches (finding 3).
- **`firstParentLog` shared by `commitsPastUpstream` and `NewestLandingOf`:** `landingchain_integration_test.go:62` (`TestBuildLandingChain`) and :275 (`TestNewestLandingOf`).
- **`forEachCommitBetween` behind `CommitLog`, `CommitMessages` and `LandingCommitsBetween`:** `parenttips_integration_test.go:463` (`TestLandingCommitsBetween_KeysTheRangesLandingsByRun`) and the other tests in that file.
- **`PullOutcome` embedding `PullResult`:** `internal/fabriccore/pull_test.go`, the `TestPullFlow` rows `FetchStage`, `FastForwarded`, `Rewound`, `Unreached`, `NoSurvivingAnchor`, `ReanchorStage` and `Reconciled`.
- **`CloneResetCommand` and `HubWorkWayForward` taking `fabriclayout.CloneOptions`:** `internal/fabriccore/clonerules_test.go`, `TestCloneRules`, rows `ResetCommand` and `ResetCommandWithEveryFlag`.
- **`TeardownOutcome.ArchiveSkipped` deleted:** `teardownchild_test.go`, row `ARecordsStoreWithNoOriginReportsNothingArchived`. The commit carries a `Loosened-Check:` trailer for it.
- **`remoteOutcome` now carrying the core `TeardownOutcome`, and the notice built from it:** `remoteteardown_test.go`, `TestNoticeRemoteTeardown` (:38).
- **`IntegrateOutcome.Replayed` and `.Skipped` deleted:** `TestIntegrateWeft`, subtest "A re-anchored upstream gets both local commits under its anchor". It still asserts `HEAD~2 == upstream`, the three tracked paths and the marker `b`, so a replayed marker commit would still fail it. The commit carries a `Loosened-Check:` trailer.
- **`unifyConflictPaths` inlined into `mergelifecycle.go` and `midmerge.go`:** `mergepaths_test.go`, `TestMergePaths_WeftPathVisibleUsesTheOSSeparator`, now scans both files.
- **`junctionNames` renamed to `WiredNames`:** `junctionnames_test.go`, `TestWiredNames_NoFallbackOnLoadFailure`.
- **`findAdoptLocalCheckedOut` returning a core struct while `ErrAdoptLocalCheckedOut` stays the refusal:** `add_adoptonly_integration_test.go:201,302`.
- **`ForeignMergeStatePresentForTest` rebuilt on `readForeignProbes`:** the existing merge-state tests that call it.
- **`PushStepForTest` and `RecordsConflictWayForwardForTest` re-pointed at the core:** the existing way-forward text tests that use them.
- **`upstreamStateOf`, shared by `readSide` and `readLocalBranch`:** the push-side and pusher-read tests (`RunCommitsAhead`, `TipsOnOrigin`, `PushClassifiedSnapshotForTest`). The mapping is unchanged.
- **`keepingFirstError` (add, checkout, clone) and remove's runners moved to `keepingLastError`:** covered only indirectly by the add, checkout, clone and remove flow tests. I found no row that asserts which error is kept when two actions fail (finding 4).
- **`stopError` shared by `runMerge` and `runLifecycle`:** the merge and lifecycle integration tests (`mergelock_integration_test.go:107`, plus the merge-scenario tests in `fabriccli`). The two new arms in `runMerge`, `MergeStopNoMerge` and `MergeStopNotConflicted`, are unreachable for merge verbs because `MergeVerdict` only returns them from `lifecycleVerdict`. No test is needed for them.
- **`addLedgerCreatedStamps` with `overwrite=false` in `addLocalCreatedStamps`:** no row found that seeds a stamp first and checks it is kept (finding 1).
- **`readJunctionFacts(j, true)` failing on an unresolvable link in `unseedJunctionRecords`, versus lenient in `seedLymJunction`:** no row found (finding 2).
- **Fallback removal in `removeStalePair` and `removeWarpWorktreeDir` reusing `req`, with force carried over:** no row found. The values are identical to the deleted `fallbackReq` (prune's `req` has `force: true`; `removeWarpWorktreeDir`'s has `force: force`), so this is not a finding.
- **`PushWeft` moved to `export_test.go`:** `onerepository_lifecycle_integration_test.go:126,490`, `mergesiblings_integration_test.go:152` and `ownerarchive_integration_test.go:171`.
- **Deleted dead code (`FirstParentCommits`, `CodeTreeAt`, `TrailerCommitsOf`):** none needed. The `TrailerCommitsOf` subtest was removed with the function.

**Findings**

1. **LOW, design.** `internal/fabricengine/replay.go:332` (`addLedgerCreatedStamps`). The merged helper's `overwrite=false` branch, which keeps an existing stamp (`originreconcilemoves.go` `addLocalCreatedStamps`), has no row I could find that would fail if it were inverted. Evidence: `replay.go:341` (the `stamped && !overwrite` check). My searches for created-stamp tests found only `ReadEndedSetForTest` (`export_test.go:1193`), which takes `localCreated` as input and does not reach `addLocalCreatedStamps`.
2. **LOW, design.** `internal/fabricengine/junction.go:578` (`readJunctionFacts`). The strict flag, which makes an unreadable link target an error in `unseedJunctionRecords` and dangling in `seedLymJunction`, has no row I found that pins either side. Evidence: `junction.go:598-604`.
3. **LOW, design.** `internal/fabricengine/handover.go:436` (`originRecordRunStatus`) and `internal/fabricengine/originreads.go:77` (`OriginRunRecordsFile`). These functions now share `originRecordRunStatus` and `originRecordsTip`, but I found no direct tests of `OriginParentRunStatus`, `OriginBattenStatus` or `OriginRunRecordsFile`. Only `OriginCodeTip` is pinned (`codetip_integration_test.go:18`). My grep for the three names in `_test.go` files returned only `codetip_integration_test.go`.
4. **NIT, design.** `internal/fabricengine/executor.go:39` (`keepingFirstError`). The first-error versus last-error choice for the add, checkout and clone flows has no row with two failing actions. Remove switched from its own keeper to `keepingLastError` with identical semantics, so this is untested but unchanged.

**Tool calls**

1. Grepped `fabricengine` tests and `export_test.go` for finalize, ended and merged-helper entry points: my context lacked the test files.
2. Read `originreconcilemoves.go:580-595` and grepped for Finalize and landing tests, to find the one caller of `withoutFinalizeEntered` and its tests.
3. Grepped for `Finalize` and `TeardownLock` rows and the `Origin*Status` callers in tests, which my context did not hold.
4. Grepped for teardown-lock record tests and the landing-reached narrowing phrases, to confirm the owed-record coverage.
5. Grepped core `replay_test.go` rows and engine tests that write status records, to confirm the narrowing coverage in core and engine.
6. Grepped `originreconcile_integration_test.go` and `pushanchored_integration_test.go` around `StatusFile` and `Runs`, to name the pinning tests.
