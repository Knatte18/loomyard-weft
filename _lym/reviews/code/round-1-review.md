---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/clone.go#checkedOutBranch
    summary: Two git ref reads became go-git reads with no fallback for ref storage other than files, so on a reftable repository checkedOutBranch fails or answers the branch .invalid, and refuseUncheckedOutWarpClone lists no remote branches and skips its refusal.
    fix: "In internal/fabricengine/clone.go, follow the fallback readLocalRefs already uses (snapshotread.go:164-176: call dotgit.ListWorktrees(dir) and test errors.Is(err, dotgit.ErrRefStorage)). In checkedOutBranch, keep gitrepo.HeadRef for files storage. On ErrRefStorage, read HEAD through git with gitrepo.New(dir).SymbolicRef(\"HEAD\") and trim refs/heads/. A failure there means a detached HEAD and gives the existing detached refusal. In refuseUncheckedOutWarpClone, keep BranchNames(originRemoteName) for files storage. On ErrRefStorage, list gitrepo.New(warpWorktreePath).ForEachRef(\"refs/remotes/\" + originRemoteName + \"/\"), trim that prefix from each name and skip HEAD. Any other listing error is still swallowed as today. Unverified: whether dotgit.ListWorktrees reports ErrRefStorage before any other error on a freshly cloned reftable repository. Also unverified: git symbolic-ref's exit code for a detached HEAD, which is 128 without -q, so the SymbolicRef error is not distinguishable from other git failures by exit code alone."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabriccore/rewrite.go#ClassifyRewrite
    summary: ClassifyRewrite still reads each earlier reflog value against origin's head with two isAncestor calls, both ways, so this pair is never moved onto the one ahead-and-behind count the board entry asks for.
    fix: "In internal/fabriccore/rewrite.go, give ClassifyRewrite one pair callback in place of the two isAncestor calls on (value, originHead), e.g. ancestry func(a, b string) (aInB, bInA bool, err error), giving inOrigin and originAbove from one call. Keep isAncestor for the dropped-commit loop, which asks about a different pair. In internal/fabricengine/reflog.go:40 (classifyRewrite), pass a closure over repo.AheadBehind(a, b) that returns counts.Ahead == 0 and counts.Behind == 0. Values equal to originHead are already removed before the loop, so the count's ancestor-or-equal reading matches. Update the fakes in internal/fabriccore/rewrite_test.go that stand in for the two isAncestor calls. Unverified: the shape of those fakes, which this review did not read."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gitrepo/gitreads_integration_test.go#TestGitReads
    summary: The new -z worktree-list parser has no row that sets Detached or Prunable, and prunable detection broke before in the engine parser it replaces, so a broken label passes every test.
    fix: "In the TestGitReads fixture, before the subtests start, add a detached linked worktree (gitkit.Git(t, clone, \"worktree\", \"add\", \"--detach\", <path>, base)). Also add a second linked worktree whose directory is then removed with os.RemoveAll, so git reports it prunable. In the Branches subtest, extend wantWorktrees so Worktrees() reports the detached one with Detached true and an empty Branch, and the removed one with Prunable true. The BranchCheckouts want list is unchanged, since a detached worktree holds no branch. Unverified: the order git lists the added worktrees in, and the Head value it reports for the removed one."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gitrepo/gitreads_integration_test.go#TestGitReads
    summary: The data-loss guard of a reset clone (countCommitsOriginLacks and ignoredWork in clone.go) now runs CountCommits with TipRefs and IgnoreMissing, and Files with CollapseDirs, and no test reaches any of those options.
    fix: "In TestGitReads/Commits, add a CountCommits row with Tips [HEAD], TipRefs [LocalBranches, Tags] and HideRefs [RemoteBranches], expecting the commits past origin. Add a row whose Hide holds strings.Repeat(\"1\", 40) with IgnoreMissing true, expecting the same count as without it and no error. In the fixture, append an ignored-directory line such as `cache/` to .git/info/exclude, not the tracked .gitignore, which would change the Status rows. Create cache/x.txt. In TestGitReads/IndexAndFiles, add a Files row with Untracked, Ignored and CollapseDirs, expecting x.log and cache/. Unverified: the exact expected counts and listing order, which the fixer reads from git while writing the rows."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:19
    summary: The new bullet was inserted between the first-parent bullet and its continuation, so the sentence saying each such method is pinned now covers only the new bullet. The section's Rule line still names only runChecked and readGoGit/dotgit local reads, contradicting the body the diff changed.
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md, move the line \"Each such method is pinned in `cmd/lym/gitrepoboundary_test.go`, like every other CLI-bound method.\" out of the new bullet. Make it a sentence after both bullets that covers the reads of both. In the section's `Rule:` line, change `gitexec.Run`/`runChecked` to name `runChecked` and its kin. Say that local reads go via `readGoGit` and `dotgit` except where the bullets below run git."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:65
    summary: The change description claims engine tests that fed git text to the removed parsers went with them. The diff changes no internal/fabricengine test file, and at the base no test referenced those parsers.
    fix: "In _lym/landing/summary.md under ## Tests, replace \"Engine tests that fed hand-written git text to the removed parsers went with them;\" with a sentence saying no engine test fed the removed parsers, so none was removed. Keep \"core tests now feed typed rows.\""
---

### [MEDIUM] Reftable repositories lose the git fallback in two clone reads

**Location:** internal/fabricengine/clone.go#checkedOutBranch, and refuseUncheckedOutWarpClone at clone.go:408

**Issue:** `checkedOutBranch` used to ask `git branch --show-current` and now asks `gitrepo.HeadRef`. `refuseUncheckedOutWarpClone` used to list `git branch --remotes` and now asks `gitrepo.BranchNames`. Both are go-git reads through `readGoGit` (refreads.go:52-68 and 141-169), and neither falls back to git when `extensions.refStorage` is not `files`. In a reftable repository `.git/HEAD` holds `ref: refs/heads/.invalid`, and the correctness fork observed this in a throwaway repository. So the clone's branch read either fails or names `.invalid`, and the unborn-clone refusal sees no remote branches. Git answered both correctly before. This changes what the clone verb leaves and which refusal it makes (D8), and it drops the fallback the focus directive asks about.

### [MEDIUM] One ancestry pair still read both ways in ClassifyRewrite

**Location:** internal/fabriccore/rewrite.go#ClassifyRewrite, driven from internal/fabricengine/reflog.go:40

**Issue:** For each earlier value, `ClassifyRewrite` calls `isAncestor(value, originHead)` and then `isAncestor(originHead, value)` (rewrite.go, the loop after `originBelowEarlier`). The engine supplies `repo.IsAncestor`, so that is two git runs on one pair, and no commit list is needed. The board entry's ahead-and-behind step asks for this pattern to become one `rev-list --left-right --count` read. The change description's claim that every such pair "now asks this once" does not hold here.

### [MEDIUM] Worktree parser labels are untested

**Location:** internal/gitrepo/gitreads_integration_test.go#TestGitReads

**Issue:** `Worktrees` parses `worktree list --porcelain -z` and sets `Detached`, `Bare` and `Prunable`. The engine maps `Detached` to `detachedBranch` and keeps `Prunable`. The fixture has two attached worktrees only. The removed engine parser carried a comment recording that an exact-match prunable check once never fired. That is a break this behaviour had before, and no test would now catch it.

### [MEDIUM] Clone overwrite guard reads are untested

**Location:** internal/gitrepo/gitreads_integration_test.go#TestGitReads

**Issue:** `storeWorkOriginLacks` and `countCommitsOriginLacks` decide whether a reset clone may overwrite a store holding work origin lacks, which guards against data loss. They now drive `CountCommits` with `TipRefs` and `IgnoreMissing`, hiding origin's advertised SHAs on stdin. `ignoredWork` drives `Files` with `CollapseDirs`. No row in `TestGitReads` uses any of these options. The only broad test found drives the untracked-file branch alone.

### [LOW] Background file's changed section left inconsistent

**Location:** pattern/PATTERN-gitrepo-client-boundary.md:19

**Issue:** The inserted bullet split the first-parent bullet from its continuation line, so the pin statement now attaches to the new bullet alone. The section's `Rule:` line still reads "`gitexec.Run`/`runChecked`" and "local reads via `readGoGit` and `dotgit`". The same diff widened the body to `runChecked` and its kin, and to git-run local reads.

### [LOW] Change description claims engine tests were removed

**Location:** _lym/landing/summary.md:65

**Issue:** The diff stat holds no `internal/fabricengine/*_test.go` file. At the base, `git grep` finds the removed parser names only in `detach.go`, `dirtiness.go`, `linechange.go` and `worktreelist.go`. So no engine test went with them, and the claim is not borne out.

## Rejected

- code-correctness finding 3, `diffNames` now listing a renamed config file's old path: D8 bounds what a verb leaves, its refusals, errors, locks and records. A read's path listing is none of those, and the change description declares the `--no-renames` listing as a behaviour note.
- code-correctness finding 4, `allDirtyPaths` returning `dir/` where it returned `dir`: this changes only refusal text and the displayed dirty list. D8 allows message wording to change, and no caller compares these values.
- code-tests finding 3, tautological `AuthorOf` and `WorktreeTree` expectations: each expected value comes from git's own plumbing, which is the contract the method's doc states ("the tree `git add -A` would stage", the commit's author as git records it). It is not computed by calling the code under test or a helper it shares.
- Merge danger: the `two-way` call holds. The diff changes no record or board format another binary reads, no config meaning, deletes no data and pushes nothing outward.
- Declared PATTERN changes: the directive declares none, so none is checked.
