```yaml
lens: code-correctness
outcome: reported
```

## code-correctness: each function or branch, the case I ran, and the result

- `readsInProcess`, wrapped handle: false, correct. Refstorage `reftable`: false, correct. A SHA-256 repository (`extensions.objectformat=sha256`): it answers true, which is **wrong** (F2). `GIT_INDEX_FILE` or `GIT_ALTERNATE_OBJECT_DIRECTORIES` set in the process environment: it answers true, which is **wrong** (F6).
- `commitOf`:
  - 40-hex name of a commit: correct.
  - Annotated tag peeling to a commit: correct.
  - Tag pointing at a tree: errAskGit, correct.
  - Short branch name or abbreviated sha: errAskGit, correct.
  - `refs/heads/../heads/main^{commit}`: resolves to main's commit, but git exits 128. **Wrong** (F5).
- `reaches`:
  - Ancestor equal to the tip: true, correct.
  - Ancestor found at step 300: true, correct.
  - Walk exhausted under 500 commits: false, correct.
  - 500 commits visited: errAskGit, correct.
  - Missing parent in a shallow clone: errAskGit, correct.
  - `storer.ErrStop` comes back as nil: correct.
- `reachesInProcess`, either end unresolvable: answered false, git asked, correct.
- `IsAncestor`, abbreviated sha: falls back to git, correct. Absent sha: git error, correct. Replace refs or grafts: go-git ignores both, so the answer can differ from git's even though the doc says it answers "as `git merge-base --is-ancestor` answers it". LOW, folded into F5's family.
- `headOutsideUpstreamInProcess`:
  - Detached HEAD (`ErrNoUpstream`): git asked, correct.
  - Upstream equal to HEAD: short-circuited earlier, correct.
  - HEAD ahead: unpushed true, correct. Upstream ahead: unpulled true, correct.
  - Upstream remote with no fetch refspec: `remoteTrackingRef` maps it to `refs/remotes/&lt;r&gt;/&lt;b&gt;`, while git's `@{u}` fails and folds to true. **Divergent** when that ref exists (F7).
- `matchesRefPatterns` and `literalRefPatterns`: correct for `refs/heads`, `refs/heads/`, `refs/heads/pa` (no match), an exact name, `""` (git asked) and `*` (git asked).
- `readRefValues`:
  - Dangling symref: errAskGit, correct.
  - Zero hash: errAskGit, correct.
  - `refs/worktree/*` in a linked worktree: git lists it, go-git does not. **Wrong** (F3).
  - Loose ref file with a name git rejects (e.g. containing a space): git skips it with a warning, go-git lists it. LOW, folded into F3.
- `describeRefValue`: commit gives Type only, correct. Annotated tag gives one-level peel, which matches `%(*objecttype)`. Missing object: an error, then git, correct.
- `refTipsInProcess`: a ref whose object is missing is listed, and git lists it too (confirmed in a scratch repo, git 2.53). Correct.
- `branchCheckoutsInProcess`:
  - Prunable worktree: both list it, correct.
  - Worktree mid-rebase: both give an empty path, correct.
  - Branch checked out in the main worktree and in a forced linked one: git names the linked one (probe: main showed `.../wt2`), the code names the main worktree. **Wrong** (F4).
- `parseReflog`:
  - Empty file: false, correct.
  - Partial last line with no newline: false, correct.
  - Entry with no message: subject "", correct.
  - Zero new name: false, correct.
  - Who-part missing its angle brackets: false, correct.
- `reflogFile`: HEAD in a linked worktree resolves to its own git dir, correct. `refs/heads/x` resolves to the common dir, correct. `refs/bisect/x` gives false, correct. `refs/a//b` gives false, correct.
- `reflogInProcess`: missing file and entry commit not in the store both fall back to git, correct. Entries come back newest first, correct.
- `commitHashInProcess`, `VerifyCommit` and `HasCommit`: unresolved revision goes to git, correct. Upper-case full hex returns lower-case, matching git. Correct. The traversal case is F5.
- `conflictedFilesInProcess`:
  - Stages 1/2/3 of one path: listed once, correct.
  - Modify/delete with two stages: listed once, correct.
  - Submodule stage: errAskGit, correct.
  - No conflicts: `[]string{}`, correct.
- `indexEntriesInProcess`:
  - Bare repository: errAskGit, correct.
  - Split index (`link`) or sparse index (`sdir`): go-git returns `ErrUnknownExtension` for lower-case extensions, so errAskGit. Correct.
  - Missing index file: empty, matching git. Correct.
- `isPlainPathspec` and `matchesPlainPathspec`:
  - `base.txt/` matches nothing, as in git. Correct.
  - `./x`, `x//y`, `/x` and `:(literal)x` all go to git, correct.
  - `.scratch` does not match `.scratchpad/...`, correct.
- `trackedFilesInProcess`: an Untracked query goes to git, correct. An unmerged entry goes to git, correct. A pathspec matching nothing returns `[]`, as git does. Correct. `GIT_INDEX_FILE` is F6.
- Rig `refAt`:
  - Absent `refs/heads/x`: "", correct.
  - `HEAD` in a removed directory or one that is no repository: git exits 128, which is a `GitError`, so it returns "" where it used to call `t.Fatalf`. **Wrong** (F1).
- Rig `syncIsAncestor` with sha inputs: correct, and errors fold to false as before.
- Rig `headBranch` on a detached HEAD: fatal, as before. Correct.

## Findings

**F1 — MEDIUM, design.** `internal/fabricengine/broadrig_test.go`, `refAt`: every `*gitexec.GitError` from `VerifyCommit` now returns "". A git failure such as exit 128 "not a git repository" or a bad revision now reads as "ref is gone" instead of failing the test. Evidence: diff 001, lines 66–71, where `ExitCode == 1` was dropped. `VerifyCommit` runs `rev-parse --verify` without `--quiet`, so a plain missing revision is also exit 128 and cannot be told apart from any other failure.

**F2 — MEDIUM, design.** `internal/gitrepo/inprocess.go`, `readsInProcess`: it never checks `extensions.objectformat`. In a SHA-256 repository go-git's `plumbing.NewHash` truncates each 64-hex ref value to 20 bytes (go-git `plumbing/hash.go:26-33`). `RefTips` and `BranchCheckouts` open no object, so they answer in process with truncated 40-hex names instead of falling back to git. Evidence: `inprocess.go:238-252`, `refscan_inprocess.go` `refTipsInProcess`. `dotgit/worktrees.go:332` shows the package does support sha256.

**F3 — LOW, design.** `internal/gitrepo/refscan_inprocess.go`, `readRefValues`: in a linked worktree, git `for-each-ref` lists that worktree's `refs/worktree/*` (and `refs/bisect/*`). go-git's `walkReferencesTree` reads `refs` only through the common dir (go-git `dotgit.go:972`, `repository_filesystem.go:85`). So `ForEachRef` and `RefTips` answer in process without them. Reproduced in a scratch repo: git listed `refs/worktree/mine` from the linked checkout.

**F4 — LOW, design.** `internal/gitrepo/refscan_inprocess.go`, `branchCheckoutsInProcess`: for a branch checked out in several worktrees it names the first, main first, while git's `%(worktreepath)` names a linked one. The parent's probe printed `main|.../wt2` with main also checked out in the main worktree. The doc comment states the main-worktree-first behaviour as fact.

**F5 — LOW, design.** `internal/gitrepo/inprocess.go`, `commitOf`: a `refs/` name holding `..` (e.g. `refs/heads/../heads/main`) is handed to go-git, whose `Join` cleans the path, so the name resolves. git rejects it with "Needed a single revision" (exit 128, scratch probe). `VerifyCommit` and `HasCommit` therefore answer a commit where git answers none. The same family: replace refs and grafts make `reaches` diverge from `merge-base --is-ancestor`, contrary to `IsAncestor`'s doc (`ancestry.go`, diff 002 lines 126–132).

**F6 — LOW, design.** `internal/gitrepo/inprocess.go`, `readsInProcess`: git children inherit `GIT_INDEX_FILE` and `GIT_ALTERNATE_OBJECT_DIRECTORIES`, because `childEnv` drops only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS` (`gitexec/gitexec.go:499-507`). The in-process `Files` and `ConflictedFiles` read `.git/index` regardless, so with either variable set the two paths give different answers.

**F7 — LOW, design.** `internal/gitrepo/push.go`, `headOutsideUpstreamInProcess`: for an upstream remote with no fetch refspec, `UpstreamSHA` maps the upstream to `refs/remotes/&lt;remote&gt;/&lt;branch&gt;` (`refreads.go:91-93`). Git's `@{u}` fails there and `HasUnpushed` folds to true. When that ref exists, the in-process walk can now answer false and skip a push. Before this diff the divergence reached only the equal-tips shortcut.

## Tool calls

1. Scratch git probe of `rev-parse` and `cat-file` on `..` ref names and of `for-each-ref` in a linked worktree with a `refs/worktree` ref. My context held no git answer for either case.
2. go-git `repository_filesystem.go` and `dotgit.go`, the `ReadDir`, `walkReferencesTree` and `readReferenceFile` source. My context lacked how go-git maps `refs` in a linked worktree and how it joins a ref path.
3. `rm -r` of the throwaway repositories I created, `.scratch/gitcheck-code-correctness` and its worktree `.scratch/gitcheck-code-correctness-wt`. Both are removed.
