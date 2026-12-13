```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach review of the plan's guards, refusals and branches.

Findings:

1. BLOCKING — Card 8, "Opening" and "Reads in host mode" (D7, "no host git command follows the worktree's HEAD or reads its in-progress state").
   Summary: the claim that every read of the worktree and its index runs under the host-git policy once `f.code` is the confined handle is false. The merge flow's reads build their own unconfined handles, and some follow HEAD.
   Evidence:
   - `internal/fabricengine/snapshotread.go:129-138`: `snapshotReader.repo` builds `gitrepo.New(dir)`, never `f.code`.
   - `internal/fabricengine/mergeguards.go:78` (`pairDirtyReasonThrough` via `codeDirtyPathsThrough(reader, f)`) feeds `mergeRun.readDirty`.
   - `internal/fabricengine/mergeguards.go:138-148`: `detachedHeadReasonThrough` reads `reader.headRef(f.warpPath)`, the worktree's HEAD, inside `mergeRun.readGuards`.
   - `readConcludeAnswer`'s `MergeAskHeadParents` reads through `reader.repo(dir)`.
   - `readSync` uses `reader.repo(f.warpPath)`.
   - Card 8 edits none of `mergeRun.readDirty`, `mergeRun.readGuards`, `codeDirtyPathsThrough` or `detachedHeadReasonThrough`, so on the host these reads run unconfined and follow HEAD.
   - The dirty and detached guards still decide on state the tent can rewrite. A tent that detaches HEAD makes `HostMergeIn` refuse with `detached_head`, though the own branch never depended on HEAD.

2. MEDIUM — Card 12, "On the host" (D7's push-round and remote-refs locks, taken "immediately before a ref-moving reset's swap").
   Summary: the guarded site, a `gitrepo` push transferring during the reset, recurs unguarded between `pushOwnBranchLeased` and `HostGit.ResetMoving`.
   Evidence:
   - Card 12 runs `pushOwnBranchLeased` first. Card 7's `ResetMoving` takes `TryHoldPushRound` and `TryHoldRemoteRefs` only afterwards.
   - The background pusher can push the own branch's old local tip to origin in that window: a fast-forward from the rewound target, which no lease rejects.
   - Origin then holds the old tip again while the swap rewinds the branch, and a later run finds remote-only commits.
   - The leased push itself goes through `gitrepo`'s push round (`internal/gitrepo/pushround.go:98` `pushInRound`), outside the round lock card 7 holds.

3. LOW — Card 6 `ResetFloorRefusal` and card 7 `ResetMoving` (D7 floor).
   Summary: the rule's "unless a floor is supplied and push skip is set" exception cannot occur.
   Evidence: card 7 skips the `ListRemote` read when push skip is set, so `OriginTip` is always empty then, and the push-skip arm of `ResetFloorRefusal` in card 6 is never reached with an origin tip.

4. LOW — Card 6 and card 7, failed origin read with no floor (D7; the parent's ruling that with no floor origin counts for nothing).
   Summary: with no floor, `ResetFloorRefusal` still refuses on `OriginReadErr`, and card 7's `ResetMoving` still reads origin under the locks. A `webster-reset` whose leased push has just succeeded can then refuse on a transient origin read, after origin moved.
   Evidence:
   - Card 6 orders "a failed origin read refuses" before the floor checks, regardless of `Floor`.
   - Card 12 calls `ResetMoving(..., "")` after `pushOwnBranchLeased`.

5. LOW — Card 7 `OpenHostGit`'s refusal of the prime.
   Summary: no real entry point in this part reaches the state this guard checks.
   Evidence: both kinds' callers are task strands that `startWorktree` (`internal/strandbroker/decidestart.go:182-195`) confines to their own task worktree. Card 10 admits only a merge task's writer or `<shortname>:<slug>:webster`, so the prime never reaches `OpenHostGit`. It stands as a fail-loud wiring guard for `tent-git-shim-broker`, and the card should say so rather than present it as a refusal.

Tool calls:
- grep of `internal/fabricengine/snapshotread.go` and `mergeguards.go` for `snapshotReader.repo`, `headCommit`, `pairDirtyReasonThrough` and `detachedHeadReasonThrough`: my context did not show which git handle the merge flow's guard reads use.
