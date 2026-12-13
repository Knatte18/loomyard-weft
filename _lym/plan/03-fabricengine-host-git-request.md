# Card 3 — fabricengine-host-git-request

**Create:**
- `plan:internal/gitrepo#Repo.StageUpdateIntoIndex` -> `func (r *Repo) StageUpdateIntoIndex(indexFile string, pathspecs []string) error`
- `plan:internal/gitrepo#Repo.HasUnmergedEntries` -> `func (r *Repo) HasUnmergedEntries() (bool, error)`
- `plan:internal/fabricengine#HostGit.StageUpdate` -> `func (h *HostGit) StageUpdate(rec *Mutations, pathspecs []string) error`
- `plan:internal/fabricengine#HostReflogMark` -> `const HostReflogMark = "lym host run"`
- `plan:internal/fabricengine#HostGitOpKind` -> `type HostGitOpKind string`
- `plan:internal/fabricengine#HostGitStage` -> `const HostGitStage HostGitOpKind = "stage"`
- `plan:internal/fabricengine#HostGitCommit` -> `const HostGitCommit HostGitOpKind = "commit"`
- `plan:internal/fabricengine#HostGitReset` -> `const HostGitReset HostGitOpKind = "reset"`
- `plan:internal/fabricengine#HostGitOp` -> `type HostGitOp struct`
- `plan:internal/fabricengine#HostGitFacts` -> `type HostGitFacts struct`
- `plan:internal/fabricengine#ReadHostGitFacts` -> `func ReadHostGitFacts(host *HostGit, l *lymcwd.Location, op HostGitOp) (HostGitFacts, error)`
- `plan:internal/fabricengine#HostGitResult` -> `type HostGitResult struct`
- `plan:internal/fabricengine#RunHostGitOperation` -> `func RunHostGitOperation(host *HostGit, l *lymcwd.Location, op HostGitOp, facts HostGitFacts) HostGitResult`
- `plan:internal/fabricengine#embeddedRepositories` -> `func embeddedRepositories(worktree string, pathspecs []string) ([]string, error)`
- `plan:internal/fabricengine_test#TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` -> `func TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts(t *testing.T)`

**Edit:**
- `internal/fabricengine#moveOwnRef`
- `cmd/lym#gitrepoPinnedRunBoundMethods`

**Extends:**
- `internal/fabricengine/doc.go`
- `internal/gitrepo/doc.go`

**Uses:**
- `internal/fabricengine#HostGit`
- `internal/fabricengine#OpenHostGit`
- `internal/fabricengine#HostGit.Close`
- `internal/fabricengine#HostGit.Commit`
- `internal/fabricengine#HostGit.ResetMoving`
- `internal/fabricengine#HostGit.ResetInPlace`
- `internal/fabricengine#HostGit.Stage`
- `internal/fabricengine#ResetMoveOptions`
- `internal/fabricengine#ResetMode`
- `internal/fabricengine#OwnBranch`
- `internal/fabricengine#Topology.PairOwnBranch`
- `internal/fabricengine#ReadTentFile`
- `internal/fabricengine#Open`
- `internal/fabricengine#NewMutations`
- `internal/fabricengine#ReadOriginFor`
- `internal/fabricengine#Fabric.MergeContinue`
- `internal/gitrepo#Repo.StageIntoIndex`
- `internal/gitrepo#Repo.IndexGitlinks`
- `internal/gitrepo#Repo.Reflog`
- `internal/gitrepo#Repo.SHAExists`
- `internal/gitrepo#Repo.IgnoredPaths`
- `internal/gitexec#StopReflogs`
- `internal/gitrepo#Repo.TryHoldPushRound`
- `internal/gitrepo#Repo.TryHoldRemoteRefs`
- `internal/gitrepo#NewAtGitDir`
- `internal/testkit/lymbin#InstallTenter`
- `internal/testkit/lymbin#ApproveTenter`
- `internal/fabricengine_test#newBroadHub`
- `internal/fabricengine_test#addBroadPair`
- `internal/fabricengine_test#commitFile`

**Intent:**
The host side of D5's git request, built on the own-branch verbs `tent-git-host-runs` adds (`HostGit`, `OpenHostGit`, `Commit`, `ResetMoving`, `ResetInPlace`, `Stage`, `PairOwnBranch`, `ReadTentFile`, `moveOwnRef`).
It reads the facts `strandbroker`'s `Decide` judges (card 4) and runs an admitted operation, and knows nothing of creel (D7).
The new code goes in a new file `internal/fabricengine/hostgitrequest.go`, the update-mode stage in `internal/gitrepo/ownbranch.go` beside `StageIntoIndex`.

**The operation.** `HostGitOp` holds `Kind HostGitOpKind`, `Pathspecs []string` (relative to the worktree root, the shim having rewritten them), `All` and `Update bool` (a stage's `-A` and `-u`), `Message string` and `AllowEmpty bool` (a commit's), and `Mode ResetMode` and `Target string` (a reset's, the full commit id the shim resolved).

**The facts.** `ReadHostGitFacts` reads, for the worktree at l, what `Decide` needs, each from lym's records, the code store's refs or the admin dir, never by following HEAD to choose the branch (D6):
- `OwnName`, `OwnTip`: the pair's branch from the slug, as the host merge entries read it (`Open` the pair at l, then `PairOwnBranch(l, l.WorktreeName)`), with no HEAD read; when that read refuses (none found, or several) `OwnRefusal` holds its text and nothing else is read.
- `HeadRef` and `HeadCommit`: the admin dir's `HEAD` read with `ReadTentFile`, `HeadRef` the branch a `ref: refs/heads/<name>` line names, empty when HEAD is detached, and `HeadCommit` that branch's tip read by its full name on the common-dir handle, or the detached id.
- `InProgress []string`: which of `MERGE_HEAD`, `rebase-merge`, `rebase-apply`, `CHERRY_PICK_HEAD` and `REVERT_HEAD` the admin dir holds, each found with `os.Lstat`, which follows no link; `MergeInProgress` reports `MERGE_HEAD` alone.
- `Unmerged`, read for a `--soft` reset alone, the one rule that needs it: whether the index holds an unmerged entry, from `HasUnmergedEntries` (new, `ls-files --unmerged -z`, a read of the index alone that runs no filter) through the confined handle.
  No other operation reads the worktree's content before `Decide`, so no fact read reaches a nested repository's filter.
- for a stage, `Embedded []string`: the paths below the root the stage's pathspecs reach (the whole tree for `All`, `Update` or no pathspec) that hold a `.git` entry, found by `embeddedRepositories`,
  and the index's gitlinks under those pathspecs from `IndexGitlinks` read through the confined handle, sorted and joined.
  `embeddedRepositories` walks the directories the pathspecs name with `filepath.WalkDir`, which descends no symlink, never into the root's own `.git`, and stops descending at each directory holding a `.git` entry, which it lists.
  It skips each directory `IgnoredPaths` reports ignored (the confined handle, one `check-ignore` per directory level it enters, which reads no file content), since no stage form takes an ignored path; a hardener's sandbox hubs under the worktree's `.lym` are such a case.
  An untracked directory that is not ignored stays listed for `Update` too, as the acceptance criterion pins `-u` and `commit -a` over an untracked embedded repository.
  A pathspec holding a glob character makes the walk start at its longest directory prefix without one; `checkGitRequest` (card 4) has already refused a pathspec opening `:` or leaving the root.
- for a reset, `TargetIsCommit` (`SHAExists` and a commit, on the common-dir handle), and only when it holds: `TargetIsOwnTip`, `TargetIsHead`, `TargetOnOwn` (target is `OwnTip` or an ancestor of it),
  `Floor` and `TargetHoldsFloor`, and `TargetInTrustedReflog`; a target that names no commit reads none of them, so `Decide` refuses it by its rule rather than the read failing.
  The floor is the tip of `refs/remotes/origin/<own>` on the common-dir handle, or, with none, the merge base of `OwnTip` with the parent branch `ReadOriginFor(l, slug)`'s `ParentBranch` names (its local tip, else origin's tracking ref); empty when neither is found (D6).
  The trusted reflog is `Reflog("refs/heads/<own>")` on the common-dir handle, kept to the entries whose subject opens with `HostReflogMark`; a branch with no reflog has none.
A failed read is the error; a missing policy is never reached here, since the caller holds an open `HostGit`.
The prime has no slug, so `ReadHostGitFacts` refuses it as a fail-loud wiring guard: the broker decides a prime refusal before it reads facts (card 4's rule), so no input reaches it.

**The mark.** `HostReflogMark` names the text every host ref move's reflog message opens with, which D6's trusted reflog keeps.
`moveOwnRef` builds its reason from the constant in place of its literal `lym host run`, so the text the reflog read keeps and the text the moves write are one constant.

**The run.** `RunHostGitOperation` runs the admitted operation and answers `HostGitResult`: `ExitCode`, `Stdout` and `Stderr`, which the shim prints and exits with (D5).
Each run records into `NewMutations(l.HubPath)`.
- A stage runs `Stage` over the pathspecs, `"."` for `All` or no pathspec, and `StageUpdate` for `Update`.
  `StageUpdate` is `Stage` with `StageUpdateIntoIndex` in place of `StageIntoIndex`: the same `index.lock`, copy, gitlink checks before and after, and rename (D7);
  `StageUpdateIntoIndex` runs `add -u -- <pathspecs>` with `GIT_INDEX_FILE` naming indexFile, `"."` when pathspecs is empty.
- A commit compares the tree `WriteTreeFromIndex` writes through the confined handle with `OwnTip`'s tree; equal and `AllowEmpty` unset answers exit 1 with git's `nothing to commit` and the way forward of staging a change first or `--allow-empty`, with nothing moved.
  Otherwise `Commit` with `OwnBranch{Name, Ref, Tip: OwnTip}`, no extra parents and the message, and stdout `[<own> <short id>] <subject>` as git prints it.
- A reset is ref-moving when the target is neither `OwnTip` nor `HeadCommit` (D6): `ResetMoving` with `ResetMoveOptions{Floor: facts.Floor}`, which tries the push round and remote-refs locks, reads the floor and origin's tip again under them and refuses with nothing changed as D7 says;
  otherwise `ResetInPlace`, which writes a detached HEAD as a no-follow file write.
  A `--hard` reset prints `HEAD is now at <short id> <subject>`, as git does.
- Every error answers exit 1 and its text, which names its way forward; `gitrepo.ErrRefMoved` answers that the branch moved since the facts were read, way forward: run the git command again.

**Gitrepo.** `cmd/lym/gitrepoboundary_test.go` pins each method whose body calls a runner, so `gitrepoPinnedRunBoundMethods` gains `StageUpdateIntoIndex` and `HasUnmergedEntries`.
`gitrepo/doc.go`'s paragraph on the plumbing writes gains the update-mode stage and the unmerged-entry read; `fabricengine/doc.go`'s paragraph on the host-git verbs gains the git request's facts and run.

**Test.** `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts`, tier1, in `fabricengine_test`, approves the host-git policy with `lymbin.ApproveTenter` after `lymbin.InstallTenter`, and turns `gitexec.StopReflogs` on for its whole run as the daemon does (card 5), so it does not run in parallel.
On a hub from `newBroadHub` with a pair from `addBroadPair` whose code store has a local origin, it holds the host-execution criterion's rows, each reading facts with `ReadHostGitFacts` and running with `RunHostGitOperation`:
- with the worktree's HEAD rewritten to another branch between the facts and the run, a commit and a ref-moving reset move no ref but the own branch, and the other branch is unchanged;
- a commit with a planted `MERGE_HEAD` makes a commit with one parent;
- a gitlink written into the worktree's index after the facts makes the stage refuse with the index unchanged;
- origin's tracking ref advanced past the target between the facts and the swap makes the reset refuse with nothing changed, and so do a push round lock the test holds (`TryHoldPushRound` on a `NewAtGitDir` handle) and a push the test sends to origin with raw git that writes no tracking ref;
  the held remote-refs lock and the `index` replaced by a symlink are `tent-git-host-runs`' own rows of `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy`, over the same `ResetMoving` and `Stage`, so this test does not repeat them;
- a `--soft` reset to an own ancestor moves the ref and leaves the index and the worktree unchanged;
- with the admin dir's `logs/HEAD` replaced by a symlink to a marker file, a commit lands and the marker is unchanged;
- after a conflicted merge, a `--hard` reset leaves no `MERGE_HEAD`, and `Fabric.MergeContinue` then makes no commit;
- under `StopReflogs`, the reflog of the own branch holds the commit's entry opening with `HostReflogMark`, and the next facts read lists that commit in the trusted reflog;
- on a pair whose branch origin does not hold, a reset's facts give `Floor` the merge base of the own tip with the parent branch the origin record names;
- the stage rows of the criterion, with a tracked gitlink in the code store and an untracked embedded repository added to the worktree, each nested repository's config naming a clean filter that writes a marker file and a `.gitattributes` selecting it:
  for each stage form the host runs (`add` with paths, `-A`, `-u`, and `commit -a`'s update-mode stage) over each of the two, the facts' `Embedded` names the repository or the gitlink, which `TestDecide` (card 4) refuses, and the marker is absent after the fact read;
  the same untracked repository under an ignored directory is not listed.
It adds nothing to a tier0 run.

**ImpactSummary:** New types and functions with no caller before card 5; `moveOwnRef` writes the same reason text through a constant; one new pinned gitrepo method.

**Commit:** 3: Read the git request's facts and run it on the own branch in fabricengine
