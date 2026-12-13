```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal or branch a card adds: can a real entry point reach it?

**Guards, reachable or not**

- **Card 2, `RunWrapped`'s refusal of a remote subcommand:** reachable.
  - In host mode `f.code` is the confined handle, and `resolveMergeSources` still calls `f.code.Fetch()` (`mergeguards.go:36`).
  - The refusal is only logged there, so it does no harm.
- **Card 3, `UpdateRefFrom` → `ErrRefMoved`:** reachable. The tent writes refs (agent policy `git-refs` `[read, write]`).
- **Card 3, `ReadTreeMove` over an uncommitted change:** reachable.
- **Card 5, `ForHostGit` with an empty tenter path:** not reachable from production. See finding 4.
- **Card 5, missing policy and unapproved policy (exit 125 mapped to `HostGitRefusal`):** reachable.
- **Card 6, `OwnBranchVerdict` none or several:** reachable. The tent can delete or create local branch refs.
- **Card 6, `HostMergeRecordRefusal`:** reachable.
  - Abort with a rewritten `warp_start`.
  - Continue with a foreign `warp_source`.
- **Card 6/7, `ResetFloorRefusal` with a floor (origin read failed, floor not held, origin not held):** not reachable from production in this part. See finding 5.
- **Card 7, `OpenHostGit`'s refusal of the prime:** a fail-loud wiring guard, exempt.
- **Card 7, `ResetMoving`'s try-lock refusal:** reachable (the background pusher holds the locks).
- **Card 7, `Stage`'s refusals:** all reachable.
  - `index.lock` already exists.
  - `index` is not a regular file.
  - A gitlink before the add, and one after it.
- **Card 7, the swap failing after the push:** reachable (the tent moves the ref).
- **Card 7, `SweepHostStageDirs` skipping a locked directory:** reachable (a detached runner outlives a daemon restart).
- **Card 8, origin record naming no parent:** reachable.
- **Card 8, fast-forward swap failure moving the index and worktree back:** reachable.
- **Card 8, foreign `MERGE_HEAD` probe through `ReadTentFile`:** reachable.
- **Card 8, the continue's recorded-merge-gone guard:** its state occurs, but no read the card specifies answers it. See finding 2.
- **Card 10, `checkGatedRequest`'s step, paths and batch refusals:** reachable by a request crafted to the broker socket.
- **Card 10, `admitGatedCaller`:** reachable from any other strand of the worktree.
- **Card 10, the same paths reaching the stage:** recurs unguarded. See findings 3 and 6.
- **Card 12, `resetTented` refusing a target other than report-head:** reachable.
- **Card 12, `HostHeadOnOwn`:** reachable.
- **Card 12, `HostResetOwnBranch`'s ancestor refusal:** reachable (the tent moves HEAD or the own ref between the check and `PlanReset`).
- **Card 12, `RemoteOnlyCommitsOf` and the lost lease:** reachable.
- **Card 12, the HEAD-on-own check:** the guarded site recurs unguarded after the reset. See finding 1.
- **Card 13, both refusal rows:**
  - Reachable in the order card 8 opens: `Open`, `PairOwnBranch`, then `OpenHostGit`.
  - `PlanReset` reaches "the run has no state.json" after `refuseBatchPairing` and `RunActive`.
- **Card 14, `tentedCodeStoreRefusal`:** reachable. It runs in `PersistentPreRunE` before `Open` and before any verb body.
- **Card 15, the in-tent skip of the fetch:** reachable.
- **Card 16, the sweep at daemon start:** reachable.

**Findings**

1. **BLOCKING · consistency · card 12 (`12-webster-reset-host-run.md`) · the HEAD check recurs unguarded after the reset.**
   - `HostHeadOnOwn` checks HEAD only before planning. The card's later steps "run as today":
     - `fabricSync` → `CommitWithTrailers`, which reads the warp HEAD.
     - `pushResetRecords` → `pairteardown.PushRun` → `fabricengine.PushPairAnchored`.
   - `PushPairAnchored` pushes the code side of the worktree from its HEAD:
     - `pushanchored.go:231` sets `warpPath`.
     - `:260` adds the code side to the push.
     - `:266` reads that side's head with `headOrEmpty(reads, path)`.
     - `pushClassified` pushes it.
   - So a tent that switches HEAD to another task's branch after the reset has the host push that branch. D10 says no gated run moves another branch, and never one taken from HEAD.
   - Evidence: `internal/webstercli/reset.go:200-224`, `internal/pairteardown/handover.go:118-129`, `internal/fabricengine/pushanchored.go:231-305`.
2. **MEDIUM · consistency · card 8 (`08-fabricengine-host-merge-steps.md`, `readRecorded` / `hostConcludeAnswer`) · the recorded-merge-gone guard has no specified answers.**
   - `JudgeRecordedMergeGone` asks for `MergeAskMergeHeads`, `MergeAskHead`, `MergeAskSourceInHead` and `MergeAskTrackedDirty` (`internal/fabriccore/merge.go:257-276`).
   - Card 8 routes `readRecorded` to `hostConcludeAnswer`, which answers only the head, merge-head and head-parents asks.
   - After a tented `git reset --hard`, `MERGE_HEAD` is gone. The guard then asks for the head, whether the source is in it, and the tracked dirt; nothing in the card answers the last two.
   - So the guard behind the criterion "after a tented `reset --hard` during a conflicted merge, `merge --continue` makes no commit" is reached only through an "unknown read" error, not by its own judgement.
   - Fix: name the host reads for `SourceInHead` (`IsAncestor` on the store handle) and `TrackedDirty` (status through the confined handle).
3. **MEDIUM · consistency · card 10 (`decideStart`/`liveRunToJoin`, `internal/strandbroker/decidestart.go:39-41, 160-175`) · a start joins a run of a different step or batch.**
   - A gated start joins any live run of the same kind and target. Only a loom-step's attempt and a loom-arbiter's envelope are compared.
   - Card 10 adds `Step`, `Paths` and `Batch` to the start's action but does not extend the join match.
   - So a `merge-stage`, `continue` or `abort` sent while a `merge-in` runs joins that run and prints its result as its own, without running.
   - Likewise a `webster-reset` of batch 3 joins one of batch 2.
   - The step validated by the guard is not the step whose result returns.
4. **LOW · design · card 5 (`ForHostGit`'s empty-tenter refusal) · its state cannot occur in production.**
   - `runBrokered` already returns a failed run when `tenting.Look() == ""` (`internal/loomcli/brokerrun.go:103-106`), before either new kind dispatches.
   - `OpenHostGit`'s only production callers are reached through that runner.
   - Only card 5's direct test row reaches the refusal.
5. **LOW · decision · cards 6/7 (`ResetFloorRefusal` with a floor; `ResetMoving`'s origin read) · no production caller supplies a floor in this part.**
   - The `webster-reset` run passes none (overview's Shared Decisions, card 12), and the merge steps use `ResetInPlace`.
   - So the floor branches are reached only by card 7's test until `tent-git-shim-broker` lands:
     - a failed origin read;
     - a floor the target lacks;
     - an origin tip the target lacks;
     - push skip.
   - Licensed by the parent's ruling recorded in the overview. Raised so the parent confirms the unreached branches ship here.
6. **LOW · design · cards 3/5/10 (`StageIntoIndex` pathspecs; the policy's `env.keep`) · pathspec magic in a conflicted path stages beyond it.**
   - `StageIntoIndex` runs `add -A -- &lt;pathspecs&gt;` with no `GIT_LITERAL_PATHSPECS`.
   - The existing index-copy helpers set it beside `GIT_INDEX_FILE` (`internal/gitrepo/indexbuild.go:13`, `treereads.go:494`).
   - The host-git policy's `env.keep` lists `GIT_INDEX_FILE` and `GIT_OPTIONAL_LOCKS` only, so a literal-pathspec variable would be stripped anyway.
   - A conflicted path whose name is pathspec magic (`*`, `:(glob)**`) passes card 10's `filepath.IsLocal` check and the flow's exact match (`mergeflow.go:496-508`). It then stages every matching path, untracked files included (`-A`).
   - Bounded: the after-add gitlink check covers the same pathspecs, and the tent writes the index anyway.
   - Fix: pass `--literal-pathspecs` on the command line, which needs no env key.

Tool calls:
1. Read `JudgeRecordedMergeGone`, `ConcludeMayHaveLanded` and `JudgeConcludeAdoption` in `fabriccore/merge.go`, plus `gitrepo`'s `StageResolved` and its literal-pathspec uses. My context did not show which asks those judges make, or how the index-copy helpers bind pathspecs.

No throwaway repository was created.
