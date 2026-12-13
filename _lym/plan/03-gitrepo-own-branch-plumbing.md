# Card 3 — gitrepo-own-branch-plumbing

**Create:**
- `plan:internal/gitrepo#NewConfined` -> `func NewConfined(path string, wrap gitexec.Wrap) *Repo`
- `plan:internal/gitrepo#NewAtGitDir` -> `func NewAtGitDir(gitDir string) *Repo`
- `plan:internal/gitrepo#ErrRefMoved` -> `var ErrRefMoved = errors.New("gitrepo: the ref moved since its old value was read")`
- `plan:internal/gitrepo#Repo.UpdateRefFrom` -> `func (r *Repo) UpdateRefFrom(ref, newSHA, oldSHA, reason string) error`
- `plan:internal/gitrepo#Repo.WriteTreeFromIndex` -> `func (r *Repo) WriteTreeFromIndex() (string, error)`
- `plan:internal/gitrepo#Repo.ReadTreeReset` -> `func (r *Repo) ReadTreeReset(tree string, worktree bool) error`
- `plan:internal/gitrepo#Repo.ReadTreeMove` -> `func (r *Repo) ReadTreeMove(from, to string) error`
- `plan:internal/gitrepo#Repo.StageIntoIndex` -> `func (r *Repo) StageIntoIndex(indexFile string, pathspecs []string) error`
- `plan:internal/gitrepo#Repo.IndexGitlinks` -> `func (r *Repo) IndexGitlinks(indexFile string, pathspecs []string) ([]string, error)`
- `plan:internal/gitrepo#IndexStage` -> `type IndexStage struct`
- `plan:internal/gitrepo#MergeTreeResult` -> `type MergeTreeResult struct`
- `plan:internal/gitrepo#Repo.MergeTreeStages` -> `func (r *Repo) MergeTreeStages(ours, theirs string) (MergeTreeResult, error)`
- `plan:internal/gitrepo#Repo.UpdateIndexInfo` -> `func (r *Repo) UpdateIndexInfo(stages []IndexStage) error`
- `plan:internal/gitrepo#Repo.TryHoldPushRound` -> `func (r *Repo) TryHoldPushRound() (release func() error, held bool, err error)`
- `plan:internal/gitrepo#Repo.TryHoldRemoteRefs` -> `func (r *Repo) TryHoldRemoteRefs() (release func() error, held bool, err error)`
- `plan:internal/gitrepo#Repo.UpdateRemoteBranchLeasedUnderHeldLocks` -> `func (r *Repo) UpdateRemoteBranchLeasedUnderHeldLocks(remote, branch, sha, expectSHA string, ns RefNamespace) error`
- `plan:internal/gitrepo#CommonDirLockFiles` -> `func CommonDirLockFiles() []string`
- `plan:internal/gitrepo_test#TestOwnBranchPlumbing` -> `func TestOwnBranchPlumbing(t *testing.T)`

**Edit:**
- `cmd/lym#gitrepoPinnedRunBoundMethods`
- `internal/gitrepo#Repo.HoldRemoteRefs`
- `internal/gitrepo#Repo.UpdateRemoteBranchLeased`
- `internal/gitrepo#Repo`
- `internal/gitrepo#Repo.run`
- `internal/gitrepo#Repo.runChecked`
- `internal/gitrepo#Repo.runCheckedStdin`
- `internal/gitrepo#Repo.runCheckedEnv`

**Extends:**
- `internal/gitrepo/doc.go`

**Uses:**
- `plan:internal/gitexec#Wrap`
- `plan:internal/gitexec#RunWrapped`
- `internal/gitrepo#pushRoundLockFileName`

**After:**
- `2-gitexec-wrapped-run`

**Intent:**
Add the `gitrepo` methods D7's plumbing needs, where the package has none, so `fabricengine` runs every host git through `gitrepo` over `gitexec`.
The methods go in a new file `internal/gitrepo/ownbranch.go`, the try-locks beside their blocking forms.

Handles:
- `Repo` gains a `wrap gitexec.Wrap` field, nil in every handle `New` and `NewBare` return.
  `run`, `runChecked`, `runCheckedStdin` and `runCheckedEnv` start git through `gitexec.RunWrapped` when it is set, and as today otherwise.
  `run` keeps its raw shape: under a wrap it answers the wrapped run's stdout, stderr and exit code the way `RunGit` does.
- `NewConfined` returns a handle on the checkout at path whose every git starts through wrap: the confined handle of the worktree and its index.
- `NewAtGitDir` returns a handle whose every git starts with `--git-dir=<gitDir>` and runs in gitDir, as `NewBare` names its directory.
  `fabricengine` builds it on the code store's common dir, so HEAD is the main worktree's and git writes no reflog in the caller's admin dir (D7).
  A git dir holds no `.git` entry, so `dotgit.Read` of it fails:
  `NewAtGitDir` presets the handle's geometry, `GitDir` and `CommonDir` both gitDir, through `geometryOnce`, so no `dotgit.Read` runs,
  and `FetchWithArgs`, the lock takers and the push round work on it.

The leased push under held locks:
- `UpdateRemoteBranchLeased` takes the push round lock and then the remote-refs lock, both blocking, so a caller that holds them would wait on itself.
- `UpdateRemoteBranchLeasedUnderHeldLocks` serves that caller and takes neither: one `git push` with `--force-with-lease`, outside `pushInRound`, then the tracking ref written through `moveTrackingRef` without `HoldRemoteRefs`.
  It validates its SHAs and answers the errors `UpdateRemoteBranchLeased` answers, and a failed tracking write is logged, never returned.
- `HoldRemoteRefs`'s doc comment names it as the one push a holder of both locks may run.
- The text it makes false changes with it: the headers of `push.go` and `remoterefslock.go` and `doc.go`'s push bullets name it as the one push that transfers under the remote-refs lock and outside the push round,
  and `UpdateRemoteBranchLeased`'s doc comment no longer calls itself the package's only force-shaped push.
- `CommonDirLockFiles` answers the names, relative to the common dir, of the lock files and the queue directory a fetch or push opens there.

`cmd/lym/gitrepoboundary_test.go` pins each method whose body calls a runner, so `gitrepoPinnedRunBoundMethods` gains each such method this card adds, `UpdateRemoteBranchLeasedUnderHeldLocks` among them.

Plumbing:
- `UpdateRefFrom` runs `update-ref -m <reason> <ref> <new> <old>`; ref is a full ref name, and old must be a full SHA.
  A failed compare answers `ErrRefMoved` wrapped with git's message, matched by git's `cannot lock ref` / `but expected` stderr; any other failure is the wrapped `*gitexec.GitError`.
- `WriteTreeFromIndex` runs `write-tree` over the checkout's own index.
- `ReadTreeReset` runs `read-tree --reset <tree>`, with `-u` when worktree is true, so the index alone or the index and the worktree take the tree.
- `ReadTreeMove` runs `read-tree -m -u <from> <to>`, git's two-tree move, which refuses with nothing changed when an uncommitted change would be overwritten; that refusal is the wrapped `*gitexec.GitError`.
- `StageIntoIndex` runs `add -A -- <pathspecs>` with `GIT_INDEX_FILE` naming indexFile, from the checkout's root; an empty pathspec list runs nothing.
- `IndexGitlinks` runs `ls-files -s -z -- <pathspecs>` against indexFile and answers the paths whose mode is `160000`, sorted.
- `IndexStage` holds `Mode`, `Object`, `Stage int` and `Path`; `MergeTreeResult` holds `Tree`, `Clean` and `Stages []IndexStage`.
- `MergeTreeStages` runs `merge-tree --write-tree -z --no-messages <ours> <theirs>`.
  It answers the tree on both a clean merge and a conflicted one (exit 1), and on a conflicted one each `<mode> <object> <stage>\t<path>` entry of the conflicted file info, in git's order.
  On git 2.53.0 that tree holds each conflicted file with its markers (D10).
- `UpdateIndexInfo` feeds `update-index --index-info`: first a mode-0 line for each distinct path of stages, which removes that path's entry, then each stage's line, so a conflicted path ends with its stages 1-3 and no stage-0 entry.
- `TryHoldPushRound` takes the push round lock (`pushRoundLockFileName` in the common dir) with `lock.TryAcquireWriteLock`, and `TryHoldRemoteRefs` the remote-refs lock the same way, passing the pause gate as `HoldRemoteRefs` does;
  each answers held false, with nothing taken, when another holder has the lock.

`doc.go` gains a paragraph naming the confined and the git-dir handle and the plumbing writes.
Every method validates a SHA argument with `validSHA` and a ref with the leading-dash check before git runs, as the package's other writes do.

`TestOwnBranchPlumbing`, tier1, in `gitrepo_test`, builds a scratch repository with gitkit and asserts, as subtests:
a confined handle whose wrap answers `env` starts git through it;
`UpdateRefFrom` moves a branch from its old SHA and answers `ErrRefMoved` with the branch unmoved when the old value is stale;
`ReadTreeReset` with and without the worktree, and `ReadTreeMove` refusing over an uncommitted change with the file unchanged;
`StageIntoIndex` stages into a copy of the index and leaves the checkout's own index unchanged, and `IndexGitlinks` lists a gitlink added with `update-index --cacheinfo 160000`;
`MergeTreeStages` on two diverged commits answers the stages of the conflicted path, and `UpdateIndexInfo` leaves `ls-files -u` listing stages 1-3 for it;
`TryHoldRemoteRefs` answers held false while the test holds the lock;
on a `NewAtGitDir` handle, `CommonDir` answers gitDir, a fetch from a local origin moves the tracking ref, and `TryHoldRemoteRefs` takes the lock.
It adds nothing to a tier0 run.

**ImpactSummary:** The four run helpers gain a wrap branch that every existing handle skips (nil wrap); every other change is new methods no caller reaches before card 7, a doc comment and the boundary test's pinned list.

**Commit:** 3: Add gitrepo's confined handle, ref compare-and-swap and index plumbing
