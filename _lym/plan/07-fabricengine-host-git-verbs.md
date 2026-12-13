# Card 7 — fabricengine-host-git-verbs

**Move:**
- `internal/fabricengine#resolvePathOwnership`
- `internal/fabricengine#resolvePairWarpCheckout`
- `internal/fabricengine#isHubBoardWorktree`
- `internal/fabricengine#isAnyWorktreeOf`
- `internal/fabricengine#pathAtOrBelow`
- `internal/fabricengine#containsCleanPath`
- `internal/fabricengine#resolveBranchOwnership`
- `internal/fabricengine#resolvePairWarpBranch`
- `internal/fabricengine#resolvePairWeftBranch`
- `internal/fabricengine#resolveManagedBranch`
- `internal/fabricengine#Fabric.describeCommits`

**Create:**
- `plan:internal/fsx#OpenBelow` -> `func OpenBelow(dir, rel string, flag int, perm fs.FileMode) (*os.File, error)`
- `plan:internal/fsx#RenameBelow` -> `func RenameBelow(dir, from, to string) error`
- `plan:internal/fsx#RemoveBelow` -> `func RemoveBelow(dir, name string) error`
- `plan:internal/lock#AcquireWriteLockNoFollow` -> `func AcquireWriteLockNoFollow(dir, rel string) (*FileLock, error)`
- `plan:internal/lock#TryAcquireWriteLockNoFollow` -> `func TryAcquireWriteLockNoFollow(dir, rel string) (*FileLock, bool, error)`
- `plan:internal/fabricengine#OwnBranch` -> `type OwnBranch struct`
- `plan:internal/fabricengine#Topology.PairOwnBranch` -> `func (t *Topology) PairOwnBranch(l *lymcwd.Location, slug string) (OwnBranch, error)`
- `plan:internal/fabricengine#ResetMode` -> `type ResetMode string`
- `plan:internal/fabricengine#ResetModeSoft` -> `const ResetModeSoft ResetMode = "soft"`
- `plan:internal/fabricengine#ResetModeMixed` -> `const ResetModeMixed ResetMode = "mixed"`
- `plan:internal/fabricengine#ResetModeHard` -> `const ResetModeHard ResetMode = "hard"`
- `plan:internal/fabricengine#HostGit` -> `type HostGit struct`
- `plan:internal/fabricengine#OpenHostGit` -> `func OpenHostGit(l *lymcwd.Location) (*HostGit, error)`
- `plan:internal/fabricengine#HostGit.Close` -> `func (h *HostGit) Close() error`
- `plan:internal/fabricengine#HostGit.Wrap` -> `func (h *HostGit) Wrap() gitexec.Wrap`
- `plan:internal/fabricengine#HostGit.Commit` -> `func (h *HostGit) Commit(rec *Mutations, own OwnBranch, extraParents []string, message string) (string, error)`
- `plan:internal/fabricengine#ResetMoveOptions` -> `type ResetMoveOptions struct`
- `plan:internal/fabricengine#HostGit.ResetMoving` -> `func (h *HostGit) ResetMoving(rec *Mutations, own OwnBranch, target string, mode ResetMode, opts ResetMoveOptions) error`
- `plan:internal/fabricengine#HostGit.ResetInPlace` -> `func (h *HostGit) ResetInPlace(rec *Mutations, target string, mode ResetMode) error`
- `plan:internal/fabricengine#HostGit.Stage` -> `func (h *HostGit) Stage(rec *Mutations, pathspecs []string) error`
- `plan:internal/fabricengine#ReadTentFile` -> `func ReadTentFile(dir, name string) ([]byte, error)`
- `plan:internal/fabricengine#WriteTentFile` -> `func WriteTentFile(dir, name string, data []byte) error`
- `plan:internal/fabricengine#removeTentFile` -> `func removeTentFile(rec *Mutations, dir, name string) error`
- `plan:internal/fabricengine#SweepHostStageDirs` -> `func SweepHostStageDirs(hubPath string) error`
- `plan:internal/fabricengine#hostStageHook` -> `var hostStageHook atomic.Pointer[func(stageDir string)]`
- `plan:internal/fabricengine#SetHostStageHook` -> `func SetHostStageHook(hook func(stageDir string))`
- `plan:internal/fabricengine#moveOwnRef` -> `func moveOwnRef(rec *Mutations, store *gitrepo.Repo, own OwnBranch, target, reason string) error`
- `plan:internal/fabricengine#resetIndexAndWorktree` -> `func resetIndexAndWorktree(rec *Mutations, confined *gitrepo.Repo, worktreePath, tree string, worktree bool) error`
- `plan:internal/fabricengine#removeMergeState` -> `func removeMergeState(rec *Mutations, gitDir string) error`
- `plan:internal/fabricengine#writeDetachedHead` -> `func writeDetachedHead(rec *Mutations, gitDir, sha string) error`
- `plan:internal/fabricengine#replaceIndex` -> `func replaceIndex(rec *Mutations, gitDir string, lock *os.File, copyPath string) error`
- `plan:internal/fabricengine#releaseIndexLock` -> `func releaseIndexLock(gitDir string, lock *os.File) error`
- `plan:internal/fabricengine#removeStageDir` -> `func removeStageDir(rec *Mutations, dir string) error`
- `plan:internal/fabricengine#pushOwnBranchLeased` -> `func pushOwnBranchLeased(rec *Mutations, store *gitrepo.Repo, own OwnBranch, target, leaseSHA string) error`
- `plan:internal/fabricengine#refuseLinkedGitFiles` -> `func refuseLinkedGitFiles(gitDir string, rels ...string) error`
- `plan:internal/testkit/lymbin#InstallTenter` -> `func InstallTenter(t *testing.T) string`
- `plan:internal/testkit/lymbin#ApproveTenter` -> `func ApproveTenter(t *testing.T, tenter, configDir string)`
- `plan:internal/fabricengine_test#TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` -> `func TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy(t *testing.T)`

**Edit:**
- `cmd/lym#fileLengthRatchet`
- `cmd/lym#destructiveGuardBannedTokens`
- `internal/lock_test#TestTryAcquireWriteLock`
- `internal/lock#FileLock`
- `internal/lock#FileLock.Release`
- `PATTERN.md`

- `pattern/PATTERN-lym-files.md`

**Extends:**
- `cmd/lym#destructiveGuardRecordingExecutors`
- `internal/fabricengine/doc.go`
- `internal/testkit/lymbin/lymbin.go`

**Uses:**
- `internal/fabricengine#Topology.runPairBranch`
- `internal/fabricengine#Topology.pairBranchReader`
- `internal/fabricengine#updateRemoteBranch`
- `internal/fabricengine_test#newBroadHub`
- `internal/fabricengine_test#addBroadPair`
- `internal/fabricengine_test#commitFile`
- `plan:internal/fabriccore#PairBranchOwn`
- `plan:internal/fabriccore#OwnBranchVerdict`
- `plan:internal/fabriccore#ResetFloorRefusal`
- `plan:internal/fabriccore#HostStageRefusal`
- `plan:internal/fabriccore#HostLinkedGitFileRefusal`
- `plan:internal/gitrepo#Repo.UpdateRemoteBranchLeasedUnderHeldLocks`
- `plan:internal/gitrepo#CommonDirLockFiles`
- `plan:internal/gitrepo#NewConfined`
- `plan:internal/gitrepo#NewAtGitDir`
- `plan:internal/gitrepo#Repo.UpdateRefFrom`
- `plan:internal/gitrepo#Repo.TryHoldPushRound`
- `plan:internal/gitrepo#Repo.TryHoldRemoteRefs`
- `plan:internal/tenting#ForHostGit`
- `plan:internal/tenting#HostGitConfigDir`
- `plan:internal/tenting#HostGitRefusal`
- `plan:internal/tenting#RefusedExitStatus`
- `internal/tenting#Confinement.CheckLine`
- `internal/tenting#ErrRefused`
- `plan:internal/lymdirs#LymHostDirName`

**After:**
- `2-gitexec-wrapped-run`
- `3-gitrepo-own-branch-plumbing`
- `5-tenting-host-git-policy`
- `6-fabriccore-own-branch-rules`

**Intent:**
D7's general `fabricengine` verbs on a pair's own branch, named with its old tip, which know nothing of creel.
Their production callers in this part are the `fabric-merge` steps (card 8) and the `webster-reset` run (card 12); `tent-git-shim-broker` adds the broker's handler.

**Room in `destroy.go`.**
`internal/fabricengine/destroy.go` is on the file-length ratchet at 2953 lines and may only shrink, while `PATTERN-fabric-boundary` keeps every destructive primitive in it.
So this card first moves the gate's read-only ownership resolvers, which destroy nothing, into a new file `internal/fabricengine/destroygate.go`:
the Move list above, `destroy.go` lines 477-774 and `describeCommits`, about 310 lines with their comments.
None holds a token `cmd/lym/destructiveguard_test.go` bans (no removal, reset, push or token literal), so the guard passes on the new file with no allowlist row.
`destroy.go`'s header comment then says it holds every destructive primitive and the gate's checks, and `destroygate.go`'s header says it holds the ownership and branch resolvers the gate reads.
The primitives below add about 205 lines, so `destroy.go` ends near 2845, and `fileLengthRatchet`'s `internal/fabricengine/destroy.go` entry is lowered to its line count after the card.

**The own branch.**
`OwnBranch` holds `Name`, `Ref` (`refs/heads/<Name>`) and `Tip`.
`PairOwnBranch` runs `runPairBranch` in `fabriccore.PairBranchOwn` mode, whose one field `pairBranchReader` reads with `localBranchExists` over each pair name, takes `OwnBranchVerdict`, and reads the tip with `RefSHA` of the full ref name;
a refusal comes back as an error carrying the verdict's text.
It never reads the task worktree's HEAD.

**No-follow access.**
`fsx.OpenBelow` opens dir, a path the host resolved itself, as a directory without following a link at its last element, then each element of rel with `openat` and `O_NOFOLLOW`.
It refuses a final element that is anything but a regular file, or a directory when flag holds `O_DIRECTORY`; with `O_CREATE` it makes the missing directories of rel with `mkdirat`; a missing file is `fs.ErrNotExist`.
`RenameBelow` and `RemoveBelow` are `renameat` and `unlinkat` through the same directory descriptor, and `RemoveBelow` refuses anything but a regular file and tolerates absence.
The three are built for Linux, where alone a host run runs, with a stub on other platforms that refuses.
`lock.AcquireWriteLockNoFollow` and its try form lock the file `OpenBelow` answers with `flock(2)`, the call gofrs/flock makes, so they exclude the holders of the existing lock functions;
gofrs/flock opens its file without `O_NOFOLLOW`, so it cannot serve here.
They refuse a tracked tree as the other acquires do, and `FileLock` holds either kind, `Release` releasing whichever it holds.

**Files the tent writes.**
`ReadTentFile`, in a new file `internal/fabricengine/tentfile.go`, reads dir's `name` through `fsx.OpenBelow`, so it refuses a symlink and anything but a regular file.
`WriteTentFile` lives in `destroy.go`, since it renames over its target and removes its sibling after a failed write, tokens `cmd/lym/destructiveguard_test.go` bans elsewhere in the package:
it creates a sibling with `OpenBelow` and `O_CREAT|O_EXCL`, writes and syncs it, and renames it over name with `RenameBelow`.
It is exported, since webster's host reset writes `state.json` through it (card 12).
They serve every tent-writable path the host reads or writes outside the confinement: the admin dir's `index`, `HEAD` and merge state files, the records side's merge files (card 8) and webster's files (card 12).

**HostGit.**
`OpenHostGit(l)` resolves the worktree's git dir and common dir with `dotgit.Read`, makes a private directory for the operation with `os.MkdirTemp` under `<UserStateDir>/<LymHostDirName>/<Hash8(l.HubPath)>/` (created 0700),
takes the write lock `<stage dir>.lock` beside it with `lock.AcquireWriteLock`, held until `Close`,
and builds two handles: `confined`, `gitrepo.NewConfined(worktree, confinement.Wrap)` over `tenting.ForHostGit(tenting.Look(), tenting.HostGitConfigDir(l.HubPath), worktree, stageDir)`, and `store`, `gitrepo.NewAtGitDir(commonDir)`.
It refuses a missing policy with `HostGitRefusal`.
Before it answers, it starts the confinement once with `CheckLine(worktree, "true")` and answers `HostGitRefusal` for an `ErrRefused`, so an unapproved policy refuses with nothing changed and before any wrapped git.
Every refusal or error after the stage directory is made removes it and releases its lock before it returns.
Its refusal of the prime (a worktree whose git dir is the common dir) is a fail-loud wiring guard: no caller of this part reaches it, since the broker places both kinds' callers in their own task worktree;
it guards `tent-git-shim-broker`'s handler, and D6 refuses every brokered operation in the prime.
A wrapped git that exits `RefusedExitStatus`, such as one after the policy changed under a run, is mapped to `HostGitRefusal` too; under the freeze verb it comes back as `*gitexec.FreezeRefusedError` with tenter's lines (card 2).
`Close` removes the stage directory through `removeStageDir` and then releases its lock; every verb's caller defers it, so the directory goes on every return path.
`Wrap` answers the confinement's `Wrap`, for a caller whose own reads of the worktree run confined (card 12).
The verbs:
- `Commit`: `WriteTreeFromIndex` on `confined`, `WriteCommitTree` on `store` with parents `own.Tip` then extraParents, `moveOwnRef` from `own.Tip`; it answers the commit.
- `ResetMoving`: `ResetMoveOptions` holds `Floor` (empty for none), `Push bool` and `PushLease string` (the origin tip the caller's own origin check read, empty when origin holds no such branch).
  Before it takes any lock it runs `refuseLinkedGitFiles` on the common dir over `logs/refs/heads/<own.Name>`, `logs/refs/remotes/origin/<own.Name>` and `CommonDirLockFiles`, so a linked one refuses with origin and the branch unmoved.
  Before anything moves it takes `store`'s `TryHoldPushRound` and then `TryHoldRemoteRefs`, refusing with nothing changed while either is held, naming a retry, and holds both until the swap is done;
  under both, with a floor and the hub's push skip unset, it reads origin's tip of `own.Name` with `ListRemote` (none when origin holds no such branch), checks `ancestry` of the floor and that tip against target, and refuses on `ResetFloorRefusal`; with no floor it reads no origin;
  with `Push` and a non-empty `PushLease` and push skip unset, `pushOwnBranchLeased` moves origin's branch to target leased on `PushLease`, so no `gitrepo` push of the background pusher transfers between the push and the swap;
  then `moveOwnRef` from `own.Tip`; `ResetModeSoft` stops there, `ResetModeMixed` resets the index from the target tree, `ResetModeHard` the index and the worktree; mixed and hard then `removeMergeState`.
  A swap that fails after the push names that origin moved and the branch did not, and a re-run, which converges.
- `ResetInPlace`: no ref moves; soft does nothing, mixed resets the index, hard the index and the worktree, from target's tree; mixed and hard `removeMergeState`;
  while the admin dir's `HEAD`, read with `ReadTentFile`, is detached, `writeDetachedHead` writes target there (D6): a host file write, never a git ref update.
- `Stage`: creates `index.lock` in the git dir with `O_CREAT|O_EXCL|O_NOFOLLOW`, refusing while it exists, naming a retry once the git that holds it ends and, when no git runs in the worktree, the removal of the stale `index.lock` from a host shell;
  opens `index` with `ReadTentFile`'s rules, refusing anything but a regular file, and copies it into the stage directory;
  returns `fabriccore.HostStageRefusal` over the gitlinks `IndexGitlinks` lists in the copy under the pathspecs, before the add and again after `StageIntoIndex` runs against the copy, dropping the copy;
  after the add it calls `hostStageHook` with the stage directory when one is set, a test seam that is nil in production;
  otherwise `replaceIndex` writes the copy into `index.lock` through the descriptor it created and renames it over `index`.
  `releaseIndexLock` removes an `index.lock` this verb created and did not rename, on every return path.
  The pathspecs keep git's pathspec meaning, so a caller that holds literal paths passes them as `:(literal)` pathspecs.
Every ref update runs on `store`, with the reason `lym host run` and the operation's name; none runs under the confinement.

**No planted link.** The tent writes the code store's `logs`, and git appends to a reflog through a link, its directories included.
The host runner stops reflog creation (card 13), and `refuseLinkedGitFiles`, in `tentfile.go`, refuses the links:
it lstats every element of each rel from gitDir down, and every entry below a rel that names a directory, and answers `HostLinkedGitFileRefusal`'s refusal over the links it finds; an absent path is no link.
`moveOwnRef` runs it over `logs/refs/heads/<own.Name>` before the update, so every own-ref move is covered.
Bound: the tent can plant a link between the lstat and git's own open, and a reflog that exists as a regular file still takes an entry.

**Primitives in `destroy.go`**, each taking `rec *Mutations` first where it mutates:
`moveOwnRef` (`refuseLinkedGitFiles` as above, then `UpdateRefFrom` with the full ref name, appending `KindRepoAdvanced`; a stale tip answers `gitrepo.ErrRefMoved` with nothing changed);
`resetIndexAndWorktree` (`ReadTreeReset`, appending `KindWorktreeReset`);
`removeMergeState` (removes `MERGE_HEAD`, `MERGE_MSG`, `MERGE_MODE`, `MERGE_RR`, `AUTO_MERGE`, `SQUASH_MSG`, `CHERRY_PICK_HEAD` and `REVERT_HEAD` from the git dir, opened without following a link, tolerating each one's absence);
`writeDetachedHead` (`WriteTentFile` of `HEAD`); `replaceIndex`; `removeStageDir` (`KindPathRemoved`);
`removeTentFile` (`RemoveBelow`, appending `KindPathRemoved` for a file it removed; card 8's merge-record delete);
`pushOwnBranchLeased` (`UpdateRemoteBranchLeasedUnderHeldLocks` of `own.Name` to target leased on leaseSHA, since `ResetMoving` holds both locks; appending `KindRemoteBranchUpdated`; a lost lease answers the `leaseLostError` `updateRemoteBranch` answers);
`WriteTentFile`; `releaseIndexLock`, which records nothing, since it only undoes the lock this verb made;
and `SweepHostStageDirs`, which removes each stage directory under the hub's `lym-host` directory whose `.lock` it can take without waiting, skipping one a live host run holds, for creel's daemon start (card 16); it records nothing, since its caller holds no mutation record.
`destructiveGuardRecordingExecutors` gains one row per primitive that records, each with its declaration prefix:
`{"moveOwnRef", "func moveOwnRef(rec *Mutations, "}`, `{"resetIndexAndWorktree", "func resetIndexAndWorktree(rec *Mutations, "}`, `{"removeMergeState", "func removeMergeState(rec *Mutations, "}`,
`{"writeDetachedHead", "func writeDetachedHead(rec *Mutations, "}`, `{"replaceIndex", "func replaceIndex(rec *Mutations, "}`, `{"removeStageDir", "func removeStageDir(rec *Mutations, "}`, `{"removeTentFile", "func removeTentFile(rec *Mutations, "}` and `{"pushOwnBranchLeased", "func pushOwnBranchLeased(rec *Mutations, "}`.
`destructiveGuardBannedTokens` gains `.UpdateRemoteBranchLeasedUnderHeldLocks(`, which the `.UpdateRemoteBranchLeased(` token does not match.
`hostStageHook` sits beside `lockWaitHook`'s kind of seam, an atomic pointer nil in production; `SetHostStageHook` goes in `internal/fabricengine/export_test.go`.

**Docs.** `doc.go` gains a paragraph on the host-git verbs and the own branch.
`PATTERN-lym-files` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-lym-files` — Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable worktree state under the user state dir; named only by `lymdirs`; temp via `lymtemp` bar host stage dirs in `lym-host`; locks via `lock`, links via `fslink`. (test) — [background](pattern/PATTERN-lym-files.md)
```

`pattern/PATTERN-lym-files.md`'s opening rule line is rewritten to the entry's new rule text, and its Machine-wide state section gains bullets for `lymdirs.LymHostDirName` (the host-private directory, one directory per hub by `Hash8` of the hub's path, one private directory per host-git operation, which the tent reads and does not write)
and `lymdirs.TenterGitDirName` (the host-git policy's config directories, which the tent reads and writes neither of nor their parent).
Its Temp root section gains a bullet naming the host's per-stage directories under `lym-host` as the exception to `lymtemp`, since the run dirs lie under the tent-writable `lym_temp` grant.

**Test support.** The tenter steps several tests share go in `internal/testkit/lymbin` (`PATTERN-test-isolation`), the one kit that may import `os/exec` and build `lym`; a new file holds them for Linux, with a stub elsewhere that skips:
`InstallTenter` builds lym with `lymbin.Build`, copies it as `tenter` into a directory put first on PATH with `t.Setenv`, and answers its path, so `tenting.Look` finds it under go test;
`ApproveTenter` runs `tenter tenter approve` with `TENTER_CONFIG_DIR` naming configDir on a pseudo-terminal from `ptykit.Open`, as its session's controlling terminal, under group kill, and answers `yes`;
it skips the test, naming the setting, where tenter refuses for `dev.tty.legacy_tiocsti` or Landlock is missing.
The package doc in `lymbin.go` names the approval among its bounds.

**Test.** `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy`, tier1, in `fabricengine_test`, sets HOME and `XDG_STATE_HOME` and puts tenter on PATH, so it does not run in parallel.
On a hub from `newBroadHub` with a pair from `addBroadPair`, it holds D7's host-git acceptance criterion and the verbs' critical branches as subtests:
with no policy copied, `Stage` refuses naming the copy and the approve line, the index unchanged; with the policy copied and not approved, it refuses the same way;
once approved, `Stage` stages a new file, the index lists it, the stage's directory under `lym-host` held the copy and git's lock while it ran (listed by a hook set with `SetHostStageHook`) and is gone after;
a confined child cannot write the admin dir's `commondir`, asserted with `Confinement.CheckLine` and skipped with tenter's reason where the namespaces layer is not enforced;
a gitlink added under the pathspecs refuses the stage and leaves the index unchanged; a path holding an untracked nested repository, which the add would turn into a gitlink, refuses after the add with the index unchanged; an `index` replaced by a symlink refuses;
`Commit` lands a commit whose parent is the own tip; `Commit` with a stale `Tip` answers `ErrRefMoved` and the branch stays;
with the branch's reflog a symlink to a file outside the worktree, `Commit` refuses, the branch and that file unchanged;
`ResetMoving` hard to an ancestor with no floor moves the branch, resets index and worktree and removes a planted `MERGE_HEAD`; it refuses while the test holds the remote-refs lock, and with a floor the target lacks;
`ResetMoving` with `Push` set and `PushLease` naming the origin tip of the pair's branch returns, with origin's branch at the target;
`ResetInPlace` mixed on a detached HEAD writes `HEAD` to the target and moves no branch;
`PairOwnBranch` answers the pair's branch while its worktree's HEAD points at another branch;
`SweepHostStageDirs` removes a leftover stage directory and keeps one whose lock the test holds.
It adds nothing to a tier0 run.
`TestTryAcquireWriteLock`, in `internal/lock`, gains the subtest that `AcquireWriteLockNoFollow` over a symlink refuses and creates nothing at its target.

**ImpactSummary:** The moved resolvers keep their names and package, so their callers compile unchanged; `FileLock` gains a second kind that only the no-follow acquires make; everything else is new, with the ratchet entry lowered and the recording-executor table extended.

**Commit:** 7: Add fabricengine's host-git verbs on a pair's own branch
