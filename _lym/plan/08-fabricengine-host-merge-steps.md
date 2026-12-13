# Card 8 — fabricengine-host-merge-steps

**Create:**
- `plan:internal/fabricengine#HostMergeIn` -> `func HostMergeIn(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#HostMergeStage` -> `func HostMergeStage(l *lymcwd.Location, paths []string) (fabriclayout.StageResult, error)`
- `plan:internal/fabricengine#HostMergeContinue` -> `func HostMergeContinue(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#HostMergeAbort` -> `func HostMergeAbort(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#runMergeResetFor` -> `func runMergeResetFor(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`
- `plan:internal/fabricengine#mergeRun.hostConcludeAnswer` -> `func (m *mergeRun) hostConcludeAnswer(ask fabriccore.MergeAsk, facts *fabriccore.ConcludeSideFacts) error`
- `plan:internal/fabricengine_test#addBroadMergeTask` -> `func addBroadMergeTask(t *testing.T, h *hubforge.Hub, beam string) string`
- `plan:internal/fabricengine_test#TestHostMerge_StepsActOnTheOwnBranchOnly` -> `func TestHostMerge_StepsActOnTheOwnBranchOnly(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric`
- `internal/fabricengine#mergeRun.reader`
- `internal/fabricengine#mergeRun.readGuards`
- `internal/fabricengine#mergeRun.readDirty`
- `internal/fabricengine#mergeRun.readStarts`
- `internal/fabricengine#mergeRun.readUpToDate`
- `internal/fabricengine#mergeRun.readHeads`
- `internal/fabricengine#mergeRun.readConclude`
- `internal/fabricengine#mergeRun.readRecorded`
- `internal/fabricengine#mergeRun.readLanded`
- `internal/fabricengine#Fabric.readForeignProbes`
- `internal/fabricengine#Fabric.loadMergeState`
- `internal/fabricengine#runMergeStart`
- `internal/fabricengine#runMergeConclude`
- `internal/fabricengine#runStageResolved`
- `internal/fabricengine#init`

**Uses:**
- `internal/fabricengine#runMergeReset`
- `internal/fabricengine#Fabric.runMerge`
- `internal/fabricengine#Fabric.runLifecycle`
- `internal/fabricengine#ReadOriginFor`
- `internal/fabricengine#sharedSnapshotReader`
- `internal/fabricengine#RepoHandles`
- `internal/fabricengine#Open`
- `internal/fabriccore#MergeInRule`
- `plan:internal/fabriccore#HostMergeRecordRefusal`
- `plan:internal/gitrepo#Repo.MergeTreeStages`
- `plan:internal/gitrepo#Repo.UpdateIndexInfo`
- `plan:internal/gitrepo#Repo.ReadTreeMove`
- `plan:internal/fabricengine#HostGit`
- `plan:internal/fabricengine#OpenHostGit`
- `plan:internal/fabricengine#Topology.PairOwnBranch`
- `plan:internal/fabricengine#ReadTentFile`
- `plan:internal/testkit/tenterkit#Install`
- `plan:internal/testkit/tenterkit#Approve`
- `internal/fabricengine_test#newBroadHub`
- `internal/fabricengine_test#addBroadPair`
- `internal/fabricengine_test#commitFile`
- `internal/fabricengine/doc.go`

**After:**
- `6-fabriccore-own-branch-rules`
- `7-fabricengine-host-git-verbs`

**Intent:**
D10's plumbing-and-confined forms of the merge steps, run by the `fabric-merge` gated kind on the host (card 13).
Each step runs fabric's existing flow for its verb in `internal/fabriccore/mergeflow.go`, with every refusal that flow gives; only the reads that follow HEAD and the runners that follow HEAD or write the index change.
The new code goes in a new file `internal/fabricengine/hostmerge.go`.

**Opening.** Each `HostMerge*` entry opens the pair at l with `Open`, reads the own branch with `PairOwnBranch(l, l.WorktreeName)`, opens a `HostGit` (deferring its `Close`), and sets them on the Fabric:
`Fabric` gains the fields `own *OwnBranch` and `host *HostGit`, nil in every Fabric `Open` and `newPaired` return, so every current caller runs as today.
With `host` set, `f.code` is replaced by the confined handle, so every read and write of the worktree and its index runs under the host-git policy; the records side runs as fabric runs it today (D11's tent writes its refs already).

**Reads in host mode.**
The flow's reads otherwise open their own unconfined handles through `snapshotReader.repo`, so in host mode `mergeRun.reader` builds its reader with shared `RepoHandles` (`sharedSnapshotReader`) whose code-checkout entry is the confined handle, and every read of the worktree and its index, the dirt included, runs under the policy.
`readGuards` in host mode reads no HEAD attachment: the own branch is named, so `Detached` is false, and the source is the parent branch's tip `HostMergeIn` set.
`readDirty` reads the tracked dirt through the confined handle.
`readStarts`, `readUpToDate` and `readHeads` read the code side's head as `own.Tip`, read by the own ref's name, never `headCommit(warpPath)`.
`readForeignProbes` reads the code side's `MERGE_HEAD` with `ReadTentFile` of the admin dir.
`readConclude`, `readRecorded` and `readLanded` call `hostConcludeAnswer` in place of `readConcludeAnswer` and `readRecordedMergeAnswer` for the code side:
it answers the head ask with the own ref's tip, the merge-head ask from the same file read, and the head-parents ask with `CommitParents` on the store handle, so no host git reads in-progress state; the records side reads as today.
`loadMergeState` reads `fabric-merge.json` with `ReadTentFile` and decodes it as `state.ReadJSON` does.
Under the lock, the record read for a continue or an abort is checked by `fabriccore.HostMergeRecordRefusal` against `own.Tip`, the parent branch's tip read by ref and whether the record's `WarpSource` is on it (`IsAncestor`);
a refusal ends the flow with the guard error naming the rule and card 6's way forward, the operator's host-shell recovery to the own tip, before any action.
The parent branch is the one `lym beam merge-parent` merges: the task's origin record (`ReadOriginFor(l, slug)`) names the beam in `ParentWorktree`, and that beam's origin record's `ParentBranch` is the branch;
an origin record that names none refuses, naming the operator's merge of the parent branch from a host shell as the way forward, since such a task was not filed by `lym beam merge-parent` and no tented step can learn its parent.

**Runners in host mode** (each branches on `env.fabric.host != nil` and runs as today otherwise):
- `runMergeStart`: the source is the record's `WarpSource`, which `HostMergeIn` sets from the parent branch's tip, so no branch is taken from the caller.
  When the source descends from `own.Tip`, `ReadTreeMove(own.Tip, source)` moves the index and the worktree, refusing as git's merge does over an uncommitted change, then `moveOwnRef` moves the branch by compare-and-swap; a failed swap moves them back with `ReadTreeMove(source, own.Tip)`; it produces `fast_forwarded`.
  Otherwise `MergeTreeStages(own.Tip, source)`; `ReadTreeMove(own.Tip, tree)` writes the result into the index and the worktree;
  a conflicted result then `UpdateIndexInfo`s the stages, so each conflicted path holds its stages and its markers; `MERGE_HEAD` (the source), `MERGE_MSG` and `MERGE_MODE` are written with `WriteTentFile`; it produces `staged` for a clean result and `conflicted` otherwise; no ref moves.
  `MergeInRule` then concludes a clean result in the same run, as it concludes a clean staged merge today; a conflicted one waits for `merge --continue`.
- `runMergeConclude`: `HostGit.Commit` with `own.Tip` and the checked `WarpSource` as parents, then `removeMergeState`; the commit is its `Produced.Commit`.
- `runStageResolved`, code side: `HostGit.Stage` with the paths.
- `runMergeResetFor` replaces `runMergeReset` in `init`'s registry: in host mode it is `HostGit.ResetInPlace(rec, action.SHA, ResetModeHard)`, which removes the merge state and moves no ref; otherwise it calls `runMergeReset`.
  An abort's target is the checked `WarpStart`, and merge-in's undo of a failed start takes the start its flow read.

`doc.go` names the host merge entries in its paragraph on the host-git verbs.

**Test.** `addBroadMergeTask`, a helper in the broad rig's test files, adds a beam pair `beam` with `--parent` the hub's prime branch through `addBroadPair`'s path, then the merge task pair `<beam>-merge-in` with `--parent <beam>`, so the task's origin record names the beam and the beam's names its parent branch; it answers the task's slug.
`TestHostMerge_StepsActOnTheOwnBranchOnly`, tier1, in `fabricengine_test`, approves the policy with `tenterkit` (not parallel), builds the pairs with `addBroadMergeTask`, and holds D10's critical merge branches as subtests:
a fast-forward `HostMergeIn` moves the own branch and deletes the record;
a clean non-fast-forward `HostMergeIn` lands a two-parent commit in the same run;
a conflicted one leaves the paths' stages 1-3 in the index, markers in the worktree and `MERGE_HEAD` naming the source, with the branch unmoved, and `HostMergeStage` then `HostMergeContinue` land a two-parent commit;
`HostMergeAbort` restores the start; after the test rewrites the record's `warp_start` to an older commit, it refuses and the branch is unchanged;
after the test rewrites a conflicted merge's record `warp_source` to a commit off the parent branch, `HostMergeContinue` refuses and makes no commit;
with the worktree's HEAD detached by the test, `HostMergeIn` still merges onto the own branch;
after a `git reset --hard` in the worktree during a conflicted merge, `HostMergeContinue` makes no commit;
with the worktree's HEAD pointed at another pair's branch, neither a merge-in nor a continue moves that branch.
It adds nothing to a tier0 run.

**ImpactSummary:** Every edited read and runner branches on a host handle only `HostMerge*` sets, so `lym fabric merge-in`, `merge`, `merge-stage` and the landing's `Merge` outside a tent run unchanged.

**Commit:** 8: Run the merge steps on the own branch through host-git plumbing
