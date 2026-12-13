# Card 8 — fabricengine-host-merge-steps

**Create:**
- `plan:internal/fabricengine#HostMergeIn` -> `func HostMergeIn(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#HostMergeStage` -> `func HostMergeStage(l *lymcwd.Location, paths []string) (fabriclayout.StageResult, error)`
- `plan:internal/fabricengine#HostMergeContinue` -> `func HostMergeContinue(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#HostMergeAbort` -> `func HostMergeAbort(l *lymcwd.Location) (fabriclayout.MergeResult, error)`
- `plan:internal/fabricengine#Fabric.UseHostRecords` -> `func (f *Fabric) UseHostRecords(host *HostGit, own OwnBranch)`
- `plan:internal/fabricengine#runMergeResetFor` -> `func runMergeResetFor(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`
- `plan:internal/fabricengine#mergeRun.hostConcludeAnswer` -> `func (m *mergeRun) hostConcludeAnswer(ask fabriccore.MergeAsk, facts *fabriccore.ConcludeSideFacts) error`
- `plan:internal/fabricengine#refuseLinkedRecordsGitFiles` -> `func refuseLinkedRecordsGitFiles(recordsPath string) error`
- `plan:internal/fabricengine_test#addBroadMergeTask` -> `func addBroadMergeTask(t *testing.T, h *hubforge.Hub, beam string) string`
- `plan:internal/fabricengine_test#TestHostMerge_StepsActOnTheOwnBranchOnly` -> `func TestHostMerge_StepsActOnTheOwnBranchOnly(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric`
- `internal/fabricengine#Fabric.commit`
- `internal/fabricengine#commitRead.lock`
- `internal/fabricengine#commitRead.readWarpHead`
- `internal/fabricengine#mergeRun.lock`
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
- `internal/fabricengine#Fabric.saveMergeState`
- `internal/fabricengine#Fabric.RecordCorrespondence`
- `internal/fabricengine#runMergeRecordDelete`
- `internal/fabricengine#runMergeStart`
- `internal/fabricengine#runMergeConclude`
- `internal/fabricengine#runStageResolved`
- `internal/fabricengine#init`

**Uses:**
- `internal/fabricengine#runMergeReset`
- `internal/fabricengine#Fabric.runMerge`
- `internal/fabricengine#Fabric.runLifecycle`
- `internal/fabricengine#OriginRecordPathFor`
- `internal/fabricengine#sharedSnapshotReader`
- `internal/fabricengine#RepoHandles`
- `internal/fabricengine#Open`
- `internal/fabriccore#MergeInRule`
- `plan:internal/fabriccore#HostMergeRecordRefusal`
- `plan:internal/fabriccore#HostConcludeRefusal`
- `plan:internal/fabriccore#HostParentRefusal`
- `plan:internal/fabriccore#HostMergeFastForwards`
- `plan:internal/fabriccore#HostMergeMessage`
- `plan:internal/fabricengine#refuseLinkedGitFiles`
- `plan:internal/gitrepo#CommonDirLockFiles`
- `internal/fabricengine#pickMergeSourceSHA`
- `internal/gitrepo#Repo.FetchWithArgs`
- `plan:internal/gitrepo#Repo.MergeTreeStages`
- `plan:internal/gitrepo#Repo.UpdateIndexInfo`
- `plan:internal/gitrepo#Repo.ReadTreeMove`
- `plan:internal/fabricengine#HostGit`
- `plan:internal/fabricengine#OpenHostGit`
- `plan:internal/fabricengine#Topology.PairOwnBranch`
- `plan:internal/fabricengine#ReadTentFile`
- `plan:internal/fabricengine#WriteTentFile`
- `plan:internal/fabricengine#removeTentFile`
- `plan:internal/lock#AcquireWriteLockNoFollow`
- `plan:internal/testkit/lymbin#InstallTenter`
- `plan:internal/testkit/lymbin#ApproveTenter`
- `internal/fabricengine_test#newBroadHub`
- `internal/fabricengine_test#addBroadPair`
- `internal/fabricengine_test#commitFile`
- `internal/fabricengine/doc.go`

**After:**
- `6-fabriccore-own-branch-rules`
- `7-fabricengine-host-git-verbs`

**Intent:**
D10's plumbing-and-confined forms of the merge steps, run by the `fabric-merge` gated kind on the host (card 13).
Each step runs fabric's existing flow for its verb in `internal/fabriccore/mergeflow.go`, with every refusal that flow gives; what changes is the reads that follow HEAD, the runners that follow HEAD or write the index, and the records-side file access below.
The new code goes in a new file `internal/fabricengine/hostmerge.go`.

**Opening.** Each `HostMerge*` entry opens the pair at l with `Open`, reads the own branch with `PairOwnBranch(l, l.WorktreeName)`, opens a `HostGit` (deferring its `Close`) and calls `UseHostRecords` with both:
`Fabric` gains the fields `own *OwnBranch`, `host *HostGit` and `hostRecords bool`, unset in every Fabric `Open` and `newPaired` return, so every current caller runs as today.
`UseHostRecords` sets all three and replaces `f.code` with host's confined handle, so every read and write of the worktree and its index runs under the host-git policy;
the records side's git runs as fabric runs it today (D11's tent writes its refs already), except that a host merge fetches nothing there (the parent tip, below), refuses a linked git file first (below) and, under the host runner, creates no reflog (card 13).

**Records-side files.** The tent writes the records worktree and its git dir, and D7 has a host run follow no link there (it names `fabric-merge.json`).
With `hostRecords` set, each file below is opened from a directory the host resolved, without following a link, and anything but a regular file refuses:
- `loadMergeState` reads `fabric-merge.json` with `ReadTentFile` and decodes it as `state.ReadJSON` does, taking no `.lock`, since every write is a rename.
- `saveMergeState` marshals the record alone and writes it with `WriteTentFile`; it keeps no key of the file it replaces.
- `runMergeRecordDelete` removes the record with `removeTentFile`.
- `mergeRun.lock` and `commitRead.lock` take the records write lock with `lock.AcquireWriteLockNoFollow` below the records worktree root and skip the `info/exclude` seeding,
  whose entries, shared by every records worktree of the store, any lock taken outside a host run seeds.
- `RecordCorrespondence` reads the correspondence index with `ReadTentFile`, upserts the entry and writes it with `WriteTentFile`, under `AcquireWriteLockNoFollow` of its `.lock`.
- `commit` starts no detached push after a records commit, since that pusher sends the branch the code worktree's HEAD names (card 12 pushes the records side itself).
- git's own records-side writes follow a link too, so `mergeRun.lock` and `commitRead.lock` run `refuseLinkedRecordsGitFiles` before they take the lock.
  It runs `refuseLinkedGitFiles` over three places.
  In the records worktree's git dir: `logs`, `COMMIT_EDITMSG`, `ORIG_HEAD`, `MERGE_HEAD`, `MERGE_MSG`, `MERGE_MODE`, `MERGE_RR`, `AUTO_MERGE` and `SQUASH_MSG`.
  In the records store's common dir: `logs`, `info/exclude` and `CommonDirLockFiles`.
  In the records worktree: its lock directory (`fabriclayout.RecordsLockDirName`), whole, which holds the records write lock, the pair's push lock and that push's holder and flag files.
  The whole `logs` trees are walked, since the tent chooses which branch the records HEAD names.
  Bound: the tent can plant a link between that check and git's own open, and a reflog that exists as a regular file still takes an entry.

**Reads in host mode.**
The flow's reads otherwise open their own unconfined handles through `snapshotReader.repo`, so in host mode `mergeRun.reader` builds its reader with shared `RepoHandles` (`sharedSnapshotReader`) whose code-checkout entry is the confined handle, and every read of the worktree and its index, the dirt included, runs under the policy.
`readGuards` in host mode reads no HEAD attachment, since the own branch is named, so `Detached` is false.
It does not call `resolveMergeSources`, whose records fetch writes `FETCH_HEAD` in the records git dir, which the tent writes, following any link planted there.
It sets `CodeSource` to the parent tip below and `SourceFound` by whether that tip resolved, and leaves `RecordsSource` empty, since the records SHA may be empty.
`commitRead.readWarpHead` in host mode reads the own branch's ref by its full name with `RefSHA` on the store handle, never the worktree's HEAD.
`readDirty` reads the tracked dirt through the confined handle.
`readStarts` and `readUpToDate` take the code side's head from `own.Tip`, the tip read when the entry opened, never `headCommit(warpPath)`.
`readHeads`, which runs after a fast-forward or a conclude has moved the ref, reads the own branch's ref anew by its full name with `RefSHA` on the store handle.
`readForeignProbes` reads the code side's `MERGE_HEAD` with `ReadTentFile` of the admin dir.
`readConclude`, `readRecorded` and `readLanded` call `hostConcludeAnswer` in place of `readConcludeAnswer` and `readRecordedMergeAnswer` for the code side, which answers every ask `JudgeConcludeAdoption`, `JudgeRecordedMergeGone` and `ConcludeMayHaveLanded` make, so no host git reads in-progress state:
- `MergeAskHead`: the own branch's ref, read anew by its full name on the store handle;
- `MergeAskMergeHeads` and `MergeAskMergeHeadExists`: the admin dir's `MERGE_HEAD` read with `ReadTentFile`, a missing file meaning none;
- `MergeAskHeadParents`: `CommitParents` on the store handle;
- `MergeAskSourceInHead`: `IsAncestor` on the store handle;
- `MergeAskTrackedDirty`: the status read through the confined handle.
The records side reads as today.
Under the lock, the record read for a continue or an abort is checked by `fabriccore.HostMergeRecordRefusal` against `own.Tip` and whether the record's `WarpSource` is on the parent branch, its refs read on the store handle (`IsAncestor`);
a refusal ends the flow with the guard error naming the rule and card 6's way forward, the operator's host-shell recovery to the own tip, before any action.
The parent branch is the one `lym beam merge-parent` merges: the task's origin record names the beam in `ParentWorktree`, and that beam's origin record's `ParentBranch` is the branch.
Both records are read with `ReadTentFile` at `OriginRecordPathFor`, and `fabriccore.HostParentRefusal` judges the two names.

**The parent tip.** It is picked by `pickMergeSourceSHA` on the store handle over `refs/heads/<parent>` and `refs/remotes/origin/<parent>`, each read with `RefSHA`: the freshness rule an in-process merge applies.
`HostMergeIn` first fetches origin on the store handle with `FetchWithArgs("--no-tags", "--no-write-fetch-head", "origin")`, a failure logged and never fatal, as today.
Before that fetch it runs `refuseLinkedGitFiles` on the common dir over `logs/refs/remotes/origin`, every log the fetch can move, and `CommonDirLockFiles`; that refusal is fatal.
No host merge fetches in the task or the records worktree.
A continue and an abort fetch nothing, and re-pick no tip:
`HostMergeRecordRefusal`'s `SourceOnParent` holds when the record's `WarpSource` is on either of the two refs,
since a commit landed on the local parent after a merge-in of origin's tip would otherwise make the pick miss the recorded source.

**Runners in host mode** (each branches on `env.fabric.host != nil` and runs as today otherwise):
- `runMergeStart`: the source is the record's `WarpSource`, which `readGuards` set from the parent tip, so no branch is taken from the caller.
  It reads whether the source descends from `own.Tip` and acts on `fabriccore.HostMergeFastForwards(action.NoFastForward, …)`, as `runMergeConclude` acts on `HostMergeMessage`; neither runner decides a rule of its own.
  On a fast-forward, `ReadTreeMove(own.Tip, source)` moves the index and the worktree, refusing as git's merge does over an uncommitted change, then `moveOwnRef` moves the branch by compare-and-swap; a failed move, a linked reflog's refusal included, moves them back with `ReadTreeMove(source, own.Tip)`; it produces `fast_forwarded`.
  Otherwise `MergeTreeStages(own.Tip, source)`; `ReadTreeMove(own.Tip, tree)` writes the result into the index and the worktree;
  a conflicted result then `UpdateIndexInfo`s the stages, so each conflicted path holds its stages and its markers; `MERGE_HEAD` (the source), `MERGE_MSG` (`HostMergeMessage` with no told, recorded or prepared message) and `MERGE_MODE` are written with `WriteTentFile`; it produces `staged` for a clean result and `conflicted` otherwise; no ref moves.
  `MergeInRule` then concludes a clean result in the same run, as it concludes a clean staged merge today; a conflicted one waits for `merge --continue`.
- `runMergeConclude`: it first reads `MERGE_HEAD` with `ReadTentFile` and, on a `HostConcludeRefusal`, makes no commit and ends the flow with that refusal.
  Then `HostGit.Commit` with `own.Tip` and the checked `WarpSource` as parents, then `removeMergeState`; the commit is its `Produced.Commit`.
  `commit-tree` takes no prepared message, so the message is `HostMergeMessage` over the action's `Message`, the record's `Message`, the admin dir's `MERGE_MSG` read with `ReadTentFile`, the parent branch and the own branch.
- `runStageResolved`, code side: `HostGit.Stage` with each path as a `:(literal)` pathspec, so a conflicted path such as `app/[id].txt` stages that file alone.
- `runMergeResetFor` replaces `runMergeReset` in `init`'s registry: in host mode it is `HostGit.ResetInPlace(rec, action.SHA, ResetModeHard)`, which removes the merge state and moves no ref; otherwise it calls `runMergeReset`.
  An abort's target is the checked `WarpStart`, and merge-in's undo of a failed start takes the start its flow read.

`doc.go` names the host merge entries in its paragraph on the host-git verbs.

**Test.** `addBroadMergeTask`, a helper in the broad rig's test files, adds a beam pair `beam` with `--parent` the hub's prime branch through `addBroadPair`'s path, then the merge task pair `<beam>-merge-in` with `--parent <beam>`, so the task's origin record names the beam and the beam's names its parent branch; it answers the task's slug.
`TestHostMerge_StepsActOnTheOwnBranchOnly`, tier1, in `fabricengine_test`, approves the policy with `lymbin.ApproveTenter` (not parallel), builds the pairs with `addBroadMergeTask`, and holds D10's critical merge branches as subtests:
a fast-forward `HostMergeIn` moves the own branch and deletes the record, and the correspondence index maps the new own tip;
`HostMergeIn` merges a parent commit only origin holds;
with the records branch's reflog a symlink to a file outside the worktree, `HostMergeIn` refuses and that file is unchanged;
a clean non-fast-forward `HostMergeIn` lands a two-parent commit in the same run, its message `Merge branch '<parent>' into <own>`, and the correspondence index maps it;
a conflicted one, over a path holding a bracket, leaves the paths' stages 1-3 in the index, markers in the worktree and `MERGE_HEAD` naming the source, with the branch unmoved;
`HostMergeStage` of that path leaves an untracked file the bracket pattern would match unstaged, and `HostMergeContinue` lands a two-parent commit;
`HostMergeAbort` restores the start; after the test rewrites the record's `warp_start` to an older commit, it refuses and the branch is unchanged;
after the test rewrites a conflicted merge's record `warp_source` to a commit off the parent branch, `HostMergeContinue` refuses and makes no commit;
with the worktree's HEAD detached by the test, `HostMergeIn` still merges onto the own branch;
after a `git reset --hard` in the worktree during a conflicted merge, `HostMergeContinue` makes no commit, and with a tracked change made after that reset it refuses with the recorded-merge-gone reason;
with `fabric-merge.json` replaced by a symlink to a file outside the worktree, `HostMergeIn` refuses and the target file is unchanged;
with the records git dir's `FETCH_HEAD` a symlink to a file outside the worktree, a `HostMergeIn` leaves that file unchanged;
with the worktree's HEAD pointed at another pair's branch, neither a merge-in nor a continue moves that branch.
It adds nothing to a tier0 run.

**ImpactSummary:** Every edited read, runner and records-file access branches on a field only `HostMerge*` and `UseHostRecords` set, so `lym fabric merge-in`, `merge`, `merge-stage`, `commit` and the landing's `Merge` outside a host run behave unchanged.

**Commit:** 8: Run the merge steps on the own branch through host-git plumbing
