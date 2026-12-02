```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, with one concrete case each, and checked for wrong results, swallowed errors and state left inconsistent on failure.

**Functions and cases run**
- `anchorchange.go` `reader()`: I ran an UnderLock read, a reread, and a rollback that starts from an action list, where no phase is set. `recordLymDirs` now runs after the upstream read instead of before. It reads only `c.weftPath`, `c.from` and `c.to`, and the upstream read changes none of them (`anchorchange.go:299-304`), so the order does not matter. Correct.
- `bolt.go` `readUpstream` with a board branch whose tracking ref is pruned: the error is no longer reported. Finding F1.
- `bolt.go` `FieldBoltBranch` with a detached HEAD: it gives `"&lt;branch&gt;"` as before. Correct.
- `bolt.go` `readSides` and `readEndedCandidates` with an unborn HEAD: `headCommit` returns `ErrNoCommits` and it ends up in `SidesErr`, as before. Correct.
- `bolt.go` ended-walk cursors: each ask reads the next step. Correct.
- `codetipsettle.go` `reader()`: `FieldSeams` now goes through the shared `readSeams`, and a failed fetch returns as before. Correct.
- `commit.go` `reader()`: the map of read closures relies on Go ≥1.22 per-iteration loop variables. The module uses `slices.Backward` (`executor.go:82`), so it is on Go ≥1.23. Correct.
- `commit.go` `readWarpHead` with an unborn warp: it sets `WarpUnborn` true with no error. With another read error it sets `WarpHeadErr`. Correct.
- `dirtiness.go` `untrackedMode` and `statusListing` with an empty status: they give "" and false. Correct.
- `executor.go` `runRule` with the `*snapshotReader` parameter: `begin` clears `done`, the statuses and the phase. Correct.
- `handover.go` `readOwedTip`, `readOwedTipAncestry`, `readOwedTipNamed` and `readParentAhead` with a missing parent branch: `branchTip` gives "" and returns. A failed fetch is wrapped as before. Correct.
- `hubpull.go` beam-upstream cursor with every beam already read: it returns nil. Correct.
- `merge.go` `reader()`: `pair()` chooses the early or locked facts from `reader.phase`. `read` and `reread` set that phase before the field reads, so the PreLock read goes to `Early` and the UnderLock read to `Locked`. Correct.
- `merge.go` `readUpToDate`, `readStarts`, `readHeads`, `readConclude`, `readRecorded`, `readLanded`, `readRecordsLanded` and `wrapMergeSyncRead` with nil and with an error: they return the same wrapped errors as before. Correct.
- `mergeguards.go` `codeDirtyPathsThrough` with a clean tree and with a status error: it gives an empty list, or the same "check for uncommitted changes" message as before. Correct.
- `mergeguards.go` `detachedHeadReasonThrough`, `sideNotSyncedToUpstream` and `readRecordedMergeAnswer` (tracked-dirty case): the status cache is dropped on every reread, so no answer is stale after an action. Correct.
- `mergelifecycle.go` `readConcludeAnswer` when HEAD cannot be read: the error is wrapped as before. Correct.
- `pairbranch.go` `pairBranchReader` when a field read fails: the field stays unmarked and the facts are still published. Correct.
- `parenttips.go` `runParentTips` with the behind and ahead fields: one read sets both flags, so the rule asks it once. Correct.
- `parenttips.go` `runFastForward` with no upstream: it gives the same error as `warpUpstreamSHA`. A dirty tree returns early. Correct.
- `pull.go` `reader()`: the hub argument is `filepath.Dir(warpPath)`, but pull asks no hub-wide field that reads it. Correct.
- `pull.go` `readWeftUpstream`, `readWarpFetch`, `warpUpstreamSHA`, `readWarpDirty`, `withTransportCause` and `primeAheadByOwedTips`: the upstream semantics are those of `upstreamSHAAt`, the old helper. Correct.
- `pull.go` `weftEndedCandidates` with `repoAt` passed as `reader.repo` or `gitrepo.New`. Correct.
- `pushanchored.go` landing reader with `pushErr` set: `facts` keeps its earlier value and is published, which matches the old behaviour of leaving the snapshot untouched. A `recordsCeilingAt` error returns as before. Correct.
- `pushclassified.go` `reader()`: `j.repo` is assigned before `j.runners` is evaluated. The detach-marker `fail` path never touches `j.repo` (`pushclassified.go:562-623`). Correct.
- `pushclassified.go` cursor `FieldPushSide` in the order lock, origin, lock, then a reread of origin after a wait: the first read sets the backoff, the origin read runs `checkOrigin`, and the last one reads the unpushed commits. Correct.
- `pushclassified.go` `checkOrigin` when the lookup fails in transit: the origin view is cleared and the transport failure returns. Correct.
- `pushclassified.go` `originBranchHeadOf` and `branchGoneOnOrigin`. Correct.
- `replay.go` `replayAhead`, `readAhead`, `readCommits`, `readBaseline` and `readEnd` with an unborn HEAD: `headCommit` returns the error and it is kept. Correct.
- `snapshotread.go` `status` with a failed read: the error is not cached and the returned slice is never mutated. The cache is cleared on a phase change and on every reread. Correct.
- `snapshotread.go` `dirty` and `upstream` with a detached HEAD: there is no upstream and no error. Correct.
- `snapshotpushowed.go` `localBranch`, `heldCeiling`, `checkedOutBranch`, `RunCommitsAhead`, `RefusedPushStands` and `TipsOnOrigin` with a detached HEAD: `checkedOutBranch` errors exactly as `CurrentBranch` did (`gitrepo.go:332-334`). An unborn branch is answered in both. Correct.
- `snapshotorigin.go` `originRecordsTip`, `codeTipAt` and `FetchedTaskBranchOnOrigin`: these are the moved bodies, with `slices.Contains` in place of the inner loop. Correct.
- `snapshotrecords.go` `RecordsBranchFile` with a missing branch: `branchExists` goes through `refTip`, which returns "" for `ErrRefNotFound` and so gives false. `PairRecordsSnapshot` and `pairRecordsTip`. Correct.

**Findings**

- **F1 — LOW, design.** Location: `internal/fabricengine/bolt.go`, `boltPullSteps.readUpstream`.
  - Summary: before, a pruned board tracking ref reached the bolt pull as `UpstreamErr`. Now it reads as "no upstream", so the pull ends quietly and the error is swallowed.
  - The old read was `s.repo.UpstreamSHA()`. Its `ErrRefNotFound` for a missing tracking ref fell into `case err != nil` and was kept. `upstreamStateOf` in `snapshotpushowed.go` maps exactly that error to "pruned".
  - The new read, `reader.upstream`, calls `Repo.Upstream`, which returns `ok=false, nil` when the tracking ref is missing (`internal/gitrepo/refreads.go:126-128`).
  - `BoltPullRule` ends on `UpstreamErr != nil || !HasUpstream` either way (`internal/fabriccore/boltpull.go:92`), so the flow stops in the same place, but the error is gone.
  - I did not read `BoltPullVerdict`, so I have not confirmed whether that verdict surfaced `UpstreamErr` to the caller.
  - Evidence: the diff of `bolt.go` (part 1, lines 202-214) and `internal/gitrepo/refreads.go:106-128`.

Tool calls:
1. Read `internal/gitrepo` `UpstreamSHA`, `Upstream`, `CurrentBranch` and `HeadRef`, and `fabriccore/boltpull.go` lines 85-100, to compare the old and new upstream and branch semantics. The manifest held only the call sites.
2. Read `AnchorChange.recordLymDirs` to check whether the moved call order matters. Its body was not in context.

I created no throwaway repositories.
