```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, finding for each behaviour the diff adds or changes the test row that would fail if it broke.

**Behaviour → pinning test**

| Behaviour | Pinned by |
|---|---|
| `StencilSource`, `StencilBaseByStamp`, the four path-taking reads | `TestStencilSource_BuildAncestryFollowsTheRevision`, `TestStencilBaseByStamp` (incl. the deleted-revision row) |
| New seam fields; `Unfinished`, `Rows`, `Rewind` parse error | `TestInstallRequiredSeams` |
| `Rewind` bytes and unknown keys | `TestReturnToPreviousTransition/KeepsTheStatusFileBytes` |
| `Rewind` write error and the engine's parse/write wording | none (F6) |
| Code-tip flow, stops and verdict | `TestCodeTipSettle`, shedengine `TestReturnToPreviousTransition` |
| Upstream-run verdict | `TestUpstreamRunUnfinished` |
| Refusals: code-tip, upstream run, pull | `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` |
| Refusals: replay, rejected push | `TestReplayRefusesAnUnsuppliedCodec` |
| `pushClassified` runs and waits no further after a refusal | none (F7) |
| Ended-set rules | `TestEndedRuns`, `TestEndedSetOnOrigin` |
| Finalize rules via replay | `TestFinalizeEntered`, `TestReplayFinalizeCheck` |
| Finalize rules via origin reconcile (`finalizeEnteredRead`) | boardengine `originreconcile_integration_test.go` rows |
| Replay classification and flow | `TestReplayClassification`, `TestReplayFlow`, the `TestRecordsReplay` and `TestBoltReplayers` seam rows, `TestBoltReplayByEntry`, heddle rows |
| `commits_dropped`, `repo_advanced`, set-aside tag entries | `boltpullfirst` tests, `TestBoltPull_ReplaysAMovedBoardAsOneFlow`, `TestBoltReplayByEntry` |
| Pull flow phases, actions, stage names | `TestPullFlow`, the `TestPull_*` tests |
| Pull record-side read errors → ending and verdict | partly none (F3) |
| Bolt pull | `TestBoltAndHubPullFlows`, `TestBoltPull_ReplaysAMovedBoardAsOneFlow`, `TestBolt_PullThenCommitWritten` |
| Hub pull flow and verdicts | `TestBoltAndHubPullFlows`, `TestPullHub_*` |
| Hub pull beam-list error keeps the pulled sides | none (F2) |
| Fast-forward and parent tips | `TestFastForwardAndParentTips`, `TestFastForwardPair_*`, `TestReadParentTips` |
| Fast-forward failed reset → returned error | none (F8) |
| `HeadAnswerKept` | `TestHeadAnswerKept`, the two `TestHeadContains*` tests |
| Reconcile flow actions | `TestReconcileSweepFlow` |
| Reconcile pair results (several details and errors) | partly none (F1) |
| Reconcile binding, no-origin engine read | none (F4) |
| Ended-reader board-name guard over the new reader | none (F5) |

**Findings**

**F1. MEDIUM, design. `internal/fabriccore/reconcile_test.go` (verdict table of `TestReconcileSweepFlow`).**
Many result branches that `reconcile.go` adds have no row.
- The verdict rows are only `Vanished`, `UnreadableLayout`, `MissingRepo`, `FailedResolve`, `FailedAdd`, `DormantWeft`, `Unmanaged`, `MoveStanding`, `FailedWire`, `RecordedAnchorWithAFailedPush` and `OneStaleRemovalFailed`.
- No row covers:
  - the successful recreate detail (`existed` or `adopted from <remote>`)
  - `stale-removal skipped:` for either `DesiredError` or `ScanError`
  - `record the anchor:` for `NamesError`, `TreeAnchorError` or a failed marker commit
  - `read the recorded anchor:`
  - `re-point junction: load fabric config:`
  - `adopt raw warp worktree:`
  - `resolve weft repo root:`
  - `restore weft lock directory:`
- A grep of the reconcile and scratch-link engine tests for `adopted from origin`, `weft lock directory restored`, `record the anchor`, `re-point junction: load` and `adopt raw warp` found nothing. `stale-removal skipped` appears in no engine test.
- Card 11 and the acceptance criteria ask for the verdict of each pair outcome in a tier0 table.
- Evidence: `internal/fabriccore/reconcile.go`, in `recreateRecordsWorktree`, `settleReconcileMarker` and `repairReconcileJunctions`; `reconcile_test.go`, the `verdicts` slice.

**F2. LOW, design. `internal/fabriccore/hubpull.go:HubPullRule` / `internal/fabricengine/hubpull.go:runPullHub`.**
- No core or engine row sets `BeamsErr`.
- Dropping the `BeamsErr` return, or losing the board and prime sides on it, fails no test, although `PullHub` promises both.
- Evidence: `boltpull_test.go`, the `HubPullRule` rows and `hubVerdicts`; `runPullHub`'s last line.

**F3. LOW, design. `internal/fabriccore/pull_test.go`.**
- `pullRecordsVerdict` loops over six read errors, but only `SidesErr` has a verdict row (`RecordsFailure`).
- `StopsErr`, `BranchErr`, `DirtyErr` and `EndedErr` have no rule or verdict row, and neither does `OpeningErr`.
- On the code side, `PrimeErr`, `WarpBranchErr` and `UnreachedErr` have no `reflog` stage row; only `RewriteErr` does.
- Dropping any of these from the lists fails no tier0 row.
- `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` and the unreadable-upstream test reach only the namespace and upstream-side errors.
- Evidence: `pull.go`, `pullRecordsVerdict` and `pullCodeVerdict`; `pull_test.go`, the `verdicts` slice.

**F4. LOW, design. `internal/fabricengine/reconcile.go:reconcileWarpBinding`.**
- The deleted `TestReconcile_NoWarpOriginIsSkipped` was the one test of the engine mapping "origin read failed or empty → empty facts".
- The core `BindingNoOrigin` row starts from facts that are already empty.
- The kept `TestReconcile_DivergentRecordIsLeftUntouched` drives only the successful read.
- The plan's shared decision keeps a tier1 test that pins an engine error mapping.
- Evidence: the diff of `warpbinding_reconcile_integration_test.go`; the `err != nil || origin == ""` branch.

**F5. LOW, design. `internal/fabricengine/boltreplay_test.go`, the "ended-set and owner readers" row.**
- The diff adds `boltPullSteps.readEndedCandidates` in `bolt.go`, the Bolt pull's new ended-set reader.
- For `bolt.go` the guard still lists only `Bolt.endedByOrigin` and `Bolt.logReplay`, so a board file name in the new reader passes.
- The diff did add `Fabric.weftEndedCandidates` for `pull.go`. `replay.go` is scanned whole.
- Evidence: the `readers` map; `bolt.go:448`.

**F6. LOW, design. `internal/fabriccli/requiredseams.go:rewindStatus` / `internal/fabricengine/codetipsettle.go` seam-call runner.**
- `Rewind`'s `writeErr` return has no row.
- The engine's two wrappings (`parse the status of %q at %s` and `write the status of %q as the previous transition left it`) have none either.
- Swapping the two returns in the engine fails nothing.
- Evidence: `TestInstallRequiredSeams` has only the parse-error case; the shedengine `TestReturnToPreviousTransition` rows have no failing rewind.

**F7. LOW, design. `internal/fabricengine/pushclassified.go:159-176`.**
- The new wrapper stops further retries and replaces `BackoffSleep` with a no-op after a refusal.
- The one test (`ARejectedBoltPushReturnsTheRefusalWithNoFailedPushRecord`) passes a no-op `BackoffSleep` and counts no retries.
- Removing the short-circuit or the sleep swap leaves it green, since the refusal is still returned afterwards.
- Evidence: `replayfinalize_integration_test.go`, the `options` in that row.

**F8. LOW, design. `internal/fabricengine/parenttips.go:runFastForward`.**
- A failed reset reaches the caller only through the new `actionErr` check, because `FastForwardVerdict` reports no refusal in that case.
- The core row `AFailedResetEndsTheFlow` checks the rule only.
- No tier1 row drives a failing reset; removing the check would return success with `NewHead` set.
- I did not search `landingshed`, `battencli`, `beamcli` or `loomcli` tests for one.
- Evidence: `runFastForward`; `parenttips_test.go`; the `TestFastForwardPair_*` rows.

**Tool calls**
1. Grep for users of the finalize check, the ended-set test export, the board-name guard's reader list and `commits_dropped` assertions: the manifest held no test files outside the diff.
2. Grep for the reconcile test names and reconcile detail assertions: the kept engine tests were not in context.
3. Grep and spans of the origin-reconcile and scratch-link tests: to see what still covers `finalizeEnteredRead` and the scratch-link exclusion.
4. The first half of the board-name guard and a grep for reconcile detail strings: to see whether the new reader files are scanned whole.
