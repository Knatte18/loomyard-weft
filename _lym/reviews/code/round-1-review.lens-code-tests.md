```yaml
lens: code-tests
outcome: reported
```

Code-tests lens: for each critical behaviour the diff adds or changes, find the test that would fail if it broke.

**List: per critical behaviour, the test that pins it**

1. **Merge reads its own pair state again under the write lock, with no early value carried over** (the early and locked facts picked by `reader.phase`): pinned by `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` (`internal/fabricengine/broadlocks_test.go:62`). It checks the starts only; dirt is in item 2.
2. **Each worktree status read is dropped on a phase change and after an action list** (`snapshotReader.read` and `reread` clearing `statuses`). This keeps the merge's locked dirty check from answering with the pre-lock status: none. No test makes a tracked change between merge's early and locked dirty reads.
3. **Classified push re-reads its side field under the lock** (the second ask, which reads the unpushed commits): pinned by `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` (`broadsync_test.go:292`). Its landing and rejection rows need the unpushed read and the origin reread.
4. **Anchored push reads its records-side landing again after each push**: pinned by the same test's rows "LandsBothSidesAndReplaysADivergedRecordsSide" and "RecordsSideOverAnUncommittedChangeIsDeferredAndOwed" (`broadsync_test.go:300`, `:447`).
5. **Pull fetches under the remote-refs lock and moves to the pushed tip**: pinned by `TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited` (`broadlocks_test.go:142`) and `TestPull_FastForwardsBothSidesAndHandlesARewrittenOrigin` (`broadsync_test.go:176`).
6. **Merge's conclude probes and merge-abort's landed probes read on every ask** (cursor fields), so no wrong commit is adopted and nothing is reset through a landed conclude: pinned by `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver`, subtests "LandsThePairAndPushesOnlyTheLandingTip" and "AConflictingPairIsRefusedReportedAbortedAndResolvedBeforeItLands" (`broadmerge_test.go:71`, `:153`).
7. **Handover reads its owed-tip ancestry and parent-ahead fields on every ask** (cursor fields): pinned by the same test's subtests "HandsOverTheUnpushedTipsUnderOwnerTagsAndResetsTheParent" and "PushesTheTipTheLastTransitionNamesToOrigin" (`broadmerge_test.go:247`, `:316`).
8. **Replay's three finalize reads run on every ask** (cursor fields): pinned by `TestReplayFinalizeCheck` (`internal/shedengine/replayfinalize_integration_test.go:51`).
9. **Commit reads an unborn warp HEAD as unborn**, which replaces `warpHeadSHA`: pinned by `TestCommit_CommitsOnlyTheNamedPathsAndRecordsEachCommit` (`broadsync_test.go:533`) for the born case only; the unborn case is a single branch, so it is no finding.
10. **A field whose read fetches runs once a phase**: this governs cost, not correctness, so it is not critical and needs no test.
11. **The diff adds, changes or removes no test.** The range stat lists no `_test.go` file, so there are no narrow tests and no loosened checks.

**Findings**

- **severity:** MEDIUM
  **class:** design
  **location:** `internal/fabricengine/snapshotread.go:120-134` (`read` and `reread` clearing `statuses`) and `internal/fabricengine/merge.go` (`readDirty` through `pairDirtyReasonThrough` → `codeDirtyPathsThrough` → `reader.status`)
  **summary:** No test would catch merge's locked dirty check answering from a status cached before the lock.
  The diff adds the status cache, kept per worktree, query and phase. If the clear on a phase change broke, a tracked change made while merge waited for the write lock would read as clean, and the merge would run over uncommitted work.
  `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` (`broadlocks_test.go:62`) commits during the wait and checks the starts, never the dirt.
  **evidence:** `snapshotread.go:120-134`; `internal/fabriccore/mergeflow.go`, the `!facts.Locked.DirtyRead` → `locked(FieldMergeDirty)` branch; `broadlocks_test.go:62`.
  **fix:** In that broadlocks test, or in a row beside it, also write a tracked change to the code checkout during the wait, and assert that the merge is refused at the dirty guard with the checkout unchanged.

No throwaway repositories created.

**Tool calls**

1. Grepped the engine tests for snapshot reader use, dirty and status tests, and lock-interleaving tests: my context did not hold the test files' contents.
2. Grepped `export_test.go` and the tests for reader exports, and for push, ended-set and handover tests: to see whether any test drives the reader's status cache.
3. Grepped the tests for dirty-before-reset, ended-set, handover and landing tests: to map critical behaviours to tests (it returned nothing because of the patterns).
4. Listed the engine's test files and the pull tests' dirty assertions: the broad test files were unknown to my context.
5. Read rows of `broadguards_test.go` and listed the broad tests' names and subtests: to map each behaviour to the test that pins it.
6. Grepped for pull-dirty and ended-set or replay tests across the repository: to check coverage outside `fabricengine`.
