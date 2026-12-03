```yaml
lens: code-tests
outcome: reported
```

I reviewed the code-tests lens: for each critical behaviour the diff adds or moves, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it**
1. **Merge sync fast-forward (`ActionFastForward` → `ActionUpstreamFastForward`).** Pinned by the core row `TestMergeFlows` "TheSyncStep…" (`mergeflow_test.go`, the `forward` action). The engine flow is covered by `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver`. The error wrap is now applied in `merge.go:162`. Covered.
2. **Takeover fast-forwards are `Unrecorded`.** Pinned by the `TestTakeOverFlows` action list (`takeover_test.go:143-145`) and engine `TestTakeOverRun_*` (`broadmerge_test.go:432`, `:550`). Covered.
3. **Pull reset from `Expect`, its seam `Warning`, and the reanchor commit on the outcome.** Pinned by `TestPullFlow` rows `FastForwardedWithAFailedWorktreeEvent`, `ResetStage`, `ReanchorStage` and `Reconciled`. Engine coverage is `TestPull_FastForwardsBothSidesAndHandlesARewrittenOrigin` (`broadsync_test.go:176`, `KindRepoAdvanced` at 203–204 and 267). Covered.
4. **Records replay dirty paths read under the replay's locks (`Produced.Paths` / `PathsErr`).** Pinned by core rows `ReplayDirtyStopGoesOn`, `ReplayDirtyWithUnreadPathsEnds`, `ReplayDirty` and `ReplayDirtyWithUnreadPaths` (`pull_test.go`). No engine test reaches the runner's read under the lock (finding 2).
5. **Commit SHA and `Committed` read from outcomes.** Pinned by `TestCommitFlow` verdict rows (`commit_test.go`) and engine `TestCommit_CommitsOnlyTheNamedPathsAndRecordsEachCommit` (`broadsync_test.go:533`). Covered.
6. **Code-tip settle's new "committed nothing" stop.** Pinned by `TestCodeTipSettle` row `NothingCommitted` (`codetipsettle_test.go`). `ReturnToPreviousTransition` appears in `broadguards_test.go:246`, but only in a required-seam refusal row. Covered at the core.
7. **Hand-over tags from outcomes, and the owed-tip origin delete gated as `OwnedPairCode` + `DirtyArchived` + `Tag`.** The core rows in `TestHandOverFlows` (`handover_test.go:180-183`, "TheNoticeNamesTheTags") pin the action fields. Engine coverage is `HandsOverTheUnpushedTipsUnderOwnerTagsAndResetsTheParent` (`broadmerge_test.go:247`) and `PushesTheTipTheLastTransitionNamesToOrigin` (`:316`). No engine test drives the give-up delete, and the base had none either. The gated delete's runner mapping is shared with the teardown delete, which `broadflows_test.go:503` exercises. Covered as well as the base covered it.
8. **Anchor change committed fact (`AnchorCommitted`) and the cause taken before the undo.** Pinned by `TestAnchorChangeFlow` rows `ADoneMoveEndsTheFlow` and `AFailureAfterTheCommitUndoesNothing` (`anchorchange_test.go:211`, `:220`). The new engine `changeCause` has no engine test that asserts which error comes back when the move fails before the undo. That is an error-selection case, not one that loses data, so it is no finding.
9. **Tracked-except dirtiness rebuilt on typed status entries (pair reset).** Pinned by `TestDestructionGate_RefusesOrActsPerCheck` row "ResetOverTrackedChangesOutsideItsOwnPathsIsRefusedAtDirtiness" (`broadguards_test.go:94-120`), which also asserts the uncommitted work is kept. Covered.
10. **Tracked-on dirtiness rebuilt on typed status entries** (replay pick, `DropLocal`, takeover replay, `ResetParentToOrigin`). No test: nothing in `internal/fabricengine/*_test.go` asserts the reason text "tracked changes on paths the act rewrites" or `ErrReplayDirty` (finding 1).
11. **Set-aside tag of ended runs' commits** (local `ActionTag` in the repository at `Path`; the Bolt hub is now resolved in the runner, with `Ended` carried on the action). The core rows `AWeftCommitUnderALiveRunIsTaggedBeforeThePick`, `AClaimedCommitOfEndedRunsIsTagged` and `AnEndedRunIsKeptAside` pin the action list. No engine test exists, and the base had none either (finding 3).
12. **New `gitrepo` writes that keep archive state** (`CreateTag`, `CreateAnnotatedTag`, `PushTag`, `UpdateRef`). No direct `gitrepo` test calls any of them; my grep counted 0 test files for each. They are reached through the engine teardown and hand-over broad tests (`broadflows_test.go:503`, `broadmerge_test.go:286`). Covered at the public surface.
13. **Removed or changed core rows.** "ReplayDirtyAsksTheDirtyPaths", "AnEndedRunAsksTheHub"/"ThenTheReplayIsListed" and the `FieldMergeAttempt` reread were each dropped together with the behaviour they pinned. The replacement rows (`ReplayDirtyStopGoesOn`, `AnEndedRunIsKeptAside`, the outcome-read `begun` rows) hold the new behaviour. No assertion was widened.
14. **Narrow tests the diff adds.** None. Every new case is a row in an existing table (`TestPullFlow`, `TestCodeTipSettle`, `TestBoltAndHubPullFlows`, `TestReplayFlow`, `TestCommitFlow`).

**Findings**

1. **MEDIUM**, design.
   - Location: `internal/fabricengine/destroy.go` `checkTrackedPathDirtiness` (`012` diff, destroy.go hunk at old 937 / new 956).
   - Summary: the tracked-on dirtiness refusal was rebuilt from porcelain parsing onto typed `Status` entries. This is the guard that stops a replay pick, a takeover replay, `DropLocal` or `ResetParentToOrigin` from moving over an uncommitted tracked change. No engine test drives a dirty tracked path on a rewritten path and asserts the `CheckDirtiness` refusal with the work kept.
   - Evidence: grep for "tracked changes on paths the act rewrites" and for `ErrReplayDirty` across `internal/fabricengine/*_test.go` returned nothing. `broadguards_test.go:94` covers only the tracked-except kind.
2. **MEDIUM**, design.
   - Location: `internal/fabricengine/runners.go` `runRecordsReplay` (`021` diff, lines 373-398).
   - Summary: after an `ErrReplayDirty` refusal, the uncommitted paths are now read inside the runner, under the replay's push and write locks. Before the change the pull held the locks across a later read. No engine test drives a pull whose records replay refuses over dirty paths, so a regression that reads the paths after the release, or loses them, goes unseen. The core rows feed made-up `Produced.Paths`.
   - Evidence: `pull_test.go` replayStopped rows; no `ErrReplayDirty` or `PullStopDirty` assertion in `internal/fabricengine/*_test.go`.
3. **MEDIUM**, design.
   - Location: `internal/fabricengine/runners.go` `runTag` Local branch and `replayBoardCheckout` (`021` diff, lines 400-417 and 510-527).
   - Summary: setting aside ended runs' commits under a local tag before the replay's reset drops them now runs through the registry's `ActionTag`, in the repository at `Path`, with `Ended` taken from the action and the Bolt hub resolved in the runner. A break there leaves those commits unreachable after the reset. No engine test asserts that the set-aside tag exists after a records or Bolt replay with an ended run; only the core action-list rows pin it.
   - Evidence: grep for set-aside, `SetAside` and `restore-failed` in `internal/fabricengine/*_test.go`, at the base and on HEAD, returned nothing. Core rows are at `replay_test.go:20` and `:71` and `boltpull_test.go` (`AnEndedRunIsKeptAside`).

I created no throwaway repositories.

Tool calls:
1. Listed the test files the range changes, test references to each new `gitrepo` method, and engine tests naming key behaviours. My context had only the diff, not the test tree.
2. Listed the broad engine test functions and the base `ActionFastForward` / Bolt fast-forward runners. I needed the base mutation entries and the merge sync wrap, which the diff did not show.
3. Grepped `merge.go` for `wrapMergeSyncError` and `broadguards_test.go` for dirtiness rows. The diff did not show the merge failure mapping or the guard table rows.
4. Grepped the engine tests for `CheckDirtiness`, `ErrReplayDirty`, owner-archive and remote-delete mutations, to find which tests pin the gated deletes and dirtiness.
5. Read part of `broadmerge_test.go` (316–432) and grepped for set-aside tests, to check the hand-over give-up path and set-aside coverage.
6. Ran `git grep` at the base for set-aside and owed-tip engine tests, to tell whether coverage was lost or never existed.
