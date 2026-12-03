```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff's changed functions, branches and error paths, comparing each against the base.

**Functions and branches checked: case run, verdict**
- `runUpstreamFastForward` (Bolt pull with `SHA` set; merge sync with `Path`=`CodeDir`; takeover with `Unrecorded`; empty `SHA` with no upstream; failing `MergeFFOnly`): correct. The base Bolt runner and the base merge `ActionFastForward` runner both appended `KindRepoAdvanced` with the target SHA, and the new runner does the same. Takeover still records nothing. `merge.go:131` sets `CodeDir` to `f.warpPath`. `mergeActionError` (`merge.go:162`) still wraps a failed fast-forward with `wrapMergeSyncError`.
- `replayBoardCheckout`, hub resolution failing: correct. It logs and sets nothing aside, exactly as the base `FieldBoltHub` read did (base `bolt.go:406-414`).
- `BoltPullVerdict` (fast-forward fails; replay dirty, conflicted or failed): correct. `Cause` and `Err` come from the outcome `Err`, which is the same raw error the base kept in facts.
- `runRecordsReplay`, refused over uncommitted paths (path read succeeds or fails): correct. The read now runs under the replay's own locks before release. `PathsErr` maps to `WeftErr = Join(replayErr, readErr)`, which matches the base's joined `DirtyErr`.
- `pullCodeVerdict`, reset or reanchor or index rebuild failing: correct. The stage names are the same, and the errors come from `ranKind(...).Err`.
- `CommitVerdict` / `commit` (warp fails; weft fails after warp; correspondence fails; warp head read fails with no failed action): correct. SHAs are read only from done outcomes, as the base runners set facts only on success. `LastFailure` gives the same error as base `steps.last`, and nil when no action failed.
- `ReturnToPreviousTransition` (a commit that changes nothing; seam parse fails): correct. The no-op becomes the verdict stop and is returned as `errors.New` with the same text the base runner error carried.
- `runCommit` routing (Slug; `StoreCode`; Fork; neither): correct. Only `commit.go:109` lists `StoreCode`, and that verb sets `env.fabric`. The no-Fork records path (code-tip settle) takes the write lock through `commitRecordsPaths`, like the base `CommitAnchoredPaths`.
- Hand-over runners (`runRefCreate`, `runRefMove`, gated `runRefDelete` with `OwnedPairCode`/`DirtyArchived`/`Origin`, `runOwnerTag`, `runParentReset`, `runNoticePost`, `runHandOverMarkWrite`) with a pair and with only the prime: correct. Ownership becomes `ownedPairWarpBranch(ref, "")` and dirtiness `dirtyArchivedOnRemote(OwnerArchiveTagName(slug, tip))`, the same as base. Only error wording changed.
- `handOverTags`, a parent reset that fails: correct. A done outcome is required, as the base runner appended only on success.
- `moveWeft` / `changeCause` / `AnchorCommitted`, content move failing after its commit: correct. `Produced.Committed` survives on the failed outcome, so no undo runs.
- `moveWeft`, unwire failing before the commit: correct. The cause is the first error before the undo outcomes, matching base `undoing`.
- `settleLymDirAfterLanding` / `wireAtTarget`, last action fails: correct. `LastFailure` equals the base `cmp.Or(err, last)`.
- `pushJob` (`pushOnce`, `retryRejection`, `classifyFailure` indexing): correct. `pushside.go:390` emits `SeamRejectionRetry`, and `pushside.go:425` emits `ActionRefDelete` with no `Ref`, so the `env.push` branches are hit. Indexing `Outcomes[i].Err` directly is at least as correct as the base `errOf` non-wait count.
- `pushRecordsSide` landing loop, push fails: correct. `LastFailure` replaces `pushErr`, and a failed push ends the rule in both.
- Replay (`runReplayPick`, `runByEntryApply`, `runByEntryCommit`, `runReplayRestore`, `runTag` Local with `Path`): correct against base. Touched paths are every commit's paths, picks are `ClassifyReplay(...).Picks`, `Paths` is the baseline exclusion, and `replay.go:541` sets `Dir`.
- `checkTrackedPathDirtiness` / `dirtyPathsOutside` (clean tree, rename, failed status read): correct. The untracked mode is the same and the failure text is the same. The typed entry path replaces the parsed "old -> new".
- `runPairPull` / `pullPairSide` (prime path and beam path): correct by inspection. `env.namedPair` stands in for the old `pairs` map.
- `remoteleftover.go` fetches through `FetchUnderHeldRemoteRefs`: same as base. Base ran the same `--refmap=` FETCH_HEAD-only fetch, unlocked.
- New gitrepo writes against the base commands (`AddWorktree` argument shapes, `CreateBranchAt` with an empty old value on a fresh bare, `SetBranchUpstream`, `CreateTag`, `WriteRootCommitAs`, `ReadTreeIntoIndex`, `SetIndexEntry`, `NewFilePatch` exit 1): correct.
- `WriteTree` with an empty entry list: possibly wrong (finding 1).

**Findings**
1. LOW, class `design`, `internal/gitrepo/objectwrites.go:278`. `WriteTree(nil)` sends `mktree -z` the input `"\x00"`, a blank record. git's mktree dies on a blank line outside batch mode, so an empty tree cannot be written, though it is a valid object. Evidence: `objectwrites.go:266-282`. I did not check whether any engine caller can pass zero entries; the seed caller passes one.

No BLOCKING or MEDIUM correctness defect found. Error selection, sentinels, produced facts and mutation-record entries match the base on every path I ran.

Outside this lens: `FetchUnderHeldRemoteRefs` serves both fetches under a held lock and unlocked FETCH_HEAD-only fetches (`recordsprobe.go:201`, `remoteleftover.go:156,191`). Its name fits only the first use.

No throwaway repository was created.

Tool calls:
1. grep of `pushside.go`, merge `CodeDir`, replay `Dir`, `StoreCode` commit users, and the base Bolt, merge and fast-forward runners: needed the base runners and rule action shapes, which the diff did not show.
2. Base `bolt.go` hub read and runners, and the new `merge.go` sync wrapping: needed the base hub-failure behaviour and where the sync error is wrapped now.
3. Base `replay.go` pick, by-entry commit and cause selection, plus the code-tip stop return: needed base error selection that the unread diff piece held.
4. New `replay.go` cause/`restoreErr` selection: needed the new replay error selection (part of call 3's output).
5. New `runByEntryApply`/`runByEntryCommit` and `FetchUnderHeldRemoteRefs` users: needed runner bodies outside the pieces I had read.
6. New and base `remoteleftover.go` fetches: needed to check whether the lock behaviour changed.
