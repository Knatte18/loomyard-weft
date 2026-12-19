---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: "The Done-when is not met: the newest tier1 git_calls for internal/fabricengine in lym gate report is 5,422, and the bar is at most 4,209 (half of 8,418); no Added after Discussion entry or ruling accepts the shortfall."
    fix: "The bar is the fabric engine's tier1 git_calls in `lym gate report`, at most 4,209 (half of 8,418). It starts from 5,422, the `latest` tier1 row of `lym gate report --slug git-reads-in-process` for internal/fabricengine, measured 2026-12-19T15:07:40 after HEAD a9d7915. The candidates I read are the reads gitrepo still runs through runChecked: rev-list (7 sites, among them CountCommits at internal/fabricengine/destroy.go:708), log (7), ls-tree (5), cat-file (5), rev-parse (3), merge-base (2) and show (1). I did not verify that moving them reaches the bar. The writer's own count puts 2,163 transport and 2,575 fixture-setup processes in the before census, and they overlap. Two choices for the run's parent: accept 5,422, about a 36% fall, as the outcome; or keep the bar, which needs the remaining reads moved and fixture-setup git in the fabricengine rig cut, measured again with lym gate report."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/gitrepo/refscan_inprocess.go#branchCheckoutsInProcess
    summary: "PATTERN-code-conventions: the new code repeats literals that already have a named constant: \"refs/heads\" and \"refs/heads/\" (localHeadsPrefix), the glob set `*?[\\` (refGlobCharacters), and \"HEAD\" (plumbing.HEAD)."
    fix: "In internal/gitrepo/refscan_inprocess.go, branchCheckoutsInProcess: replace `strings.TrimPrefix(value.name, \"refs/heads/\")` with `strings.TrimPrefix(value.name, localHeadsPrefix)`, and the pattern `[]string{\"refs/heads\"}` with `[]string{strings.TrimSuffix(localHeadsPrefix, \"/\")}`. localHeadsPrefix is an unexported const in internal/gitrepo/refnamespace.go:10, in the same package. In reflogFile, replace `case ref == \"HEAD\":` with `case ref == string(plumbing.HEAD):`; plumbing is already imported. In internal/gitrepo/treereads.go, isPlainPathspec: replace the literal `*?[\\` in strings.ContainsAny with refGlobCharacters, or with one new package constant both functions share if a pathspec glob set should be named apart from a ref glob set. The \"logs\" directory name in reflogFile becomes a named constant too."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/inprocess.go#readsInProcess
    summary: "readsInProcess admits a SHA-256 repository, where go-git's plumbing.NewHash cuts each 64-hex ref value to 20 bytes, so RefTips and BranchCheckouts answer in process with wrong names; it also ignores the GIT_* variables a git child inherits, such as GIT_INDEX_FILE and GIT_ALTERNATE_OBJECT_DIRECTORIES."
    fix: "In internal/gitrepo/inprocess.go, readsInProcess: add a named constant for the lower-cased key `extensions.objectformat` beside refStorageKey. Return false when the listing holds that key with a value other than `sha1`, compared case-insensitively. Also return false when the process environment sets any variable that changes what a git child reads and that gitexec's childEnv (internal/gitexec/gitexec.go:499) passes through: GIT_INDEX_FILE, GIT_OBJECT_DIRECTORY, GIT_ALTERNATE_OBJECT_DIRECTORIES, GIT_NAMESPACE and GIT_REPLACE_REF_BASE, named in one package-level slice. Update readsInProcess's doc comment and the doc.go paragraph that lists the fallback conditions. Unverified: that go-git's open succeeds at all on a SHA-256 repository through openGoGitWithUnvalidatedBranchConfig, which I read only as far as git.Open; it does not check extensions."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/broadrig_test.go#refAt
    summary: "Loosened check with no Loosened-Check trailer: refAt now returns \"\" for every *gitexec.GitError, not only rev-parse --quiet's exit 1, so a repository that is gone or broken reads as an absent ref; the tip helper in broadhostmerge_linux_test.go and commitFileAt also moved from syncGit, which fails the test on any git error, to refAt."
    fix: "In internal/fabricengine/broadrig_test.go, refAt: keep the in-process RefSHA shortcut for an absent full ref name and the VerifyCommit success path. When VerifyCommit returns an error, run the old `gitexec.Run(gitArgsFor(repo, []string{\"rev-parse\", \"--verify\", \"--quiet\", ref + \"^{commit}\"}), repo)` and return \"\" only when it fails with a *gitexec.GitError of ExitCode 1, calling t.Fatalf on every other error. The not-found path costs a git process only for a revision that is not a plain refs/ name. Unverified: that each test asserting a ref is gone still fails when the ref stands, once the fold is narrowed."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Figures
    summary: "The change description's figures and checks do not match the current tree: the after figure 6,020 is not the current code's (gate report gives 5,422); the commit it says came last is not the last one; the 7,037 and 3,391 before figures equal the tier2 baselines' git_calls while the text calls them a tier1 run; it says the parity rows have not run, though a verify run measured the packages after HEAD; and it claims a SHA-256 repository falls back to git, which no check makes true."
    fix: "In _lym/landing/summary.md: under ## Figures, give the before and after tier1 git_calls for internal/fabricengine and internal/fabriccli from `lym gate report --slug git-reads-in-process` for the current tree (5,422 and 3,012 latest), name the command and say whether the before figures are tier1 or tier2. Drop the sentence that the fabricengine after figure was taken before the last commit, and the sentence that no figure was taken after it. Split the fall into the test rig's share (refAt, headBranch, syncIsAncestor) and production code's share, or state that the census cannot tell them apart. Under ## To check by hand, drop the line that says the new parity rows have not run, since the review's unrun list is none. Replace the SHA-256 clause with what the code does once F3 is fixed."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md#Figures
    summary: "The board entry's first Change bullet asks for a listing of every git process fabricengine and fabriccli start through gitrepo in a tier1 run, grouped by subcommand; neither the diff nor the change description holds one."
    fix: "Add to _lym/landing/summary.md a table per package (internal/fabricengine, internal/fabriccli) of the git processes a tier1 run of the current tree starts through internal/gitrepo, one row per subcommand with its count, each read subcommand marked moved in process or kept on git with the one-line reason. Take it from a costkit census of the current tree, as the writer's own .scratch/census files were taken before the last commits."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: "Read subcommands the board entry names (log, rev-list, ls-tree, cat-file, rev-parse, show, merge-base) still run git from gitrepo, and the change description gives a reason for none of them beyond the first-parent walks and the porcelain status."
    fix: "Using the F6 listing, either move each remaining read subcommand that fabricengine or fabriccli reach in a tier1 run onto the in-process reader, among them CountCommits' rev-list (called from internal/fabricengine/destroy.go:708), or add one line per kept read to ## Design decisions in _lym/landing/summary.md naming why git must answer it."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: "The fourth Change bullet, to batch a write sequence into one process where git allows it, is not built, and the change description names no sequence it examined."
    fix: "Batch a write sequence fabric runs back to back through gitrepo into one git process where git allows it, such as consecutive update-ref calls into one `update-ref --stdin` transaction. Otherwise list in ## Design decisions of _lym/landing/summary.md each sequence examined and why git cannot batch it."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:16
    summary: "The rule background still says a ref listing, a worktree listing and a commit count run git because their answer is git's own; the diff moves ForEachRef, RefTips, BranchCheckouts and the HasUnpushed and HasUnpulled checks in process, and leaves the background unedited."
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md, the bullet that opens `A local read runs git too where its answer is git's own judgment or listing`: remove the ref listing and the worktree listing from its list. Add a sentence, as the bullet already holds for the config listing, saying that the ref listings, branch checkouts, reflogs, commit probes, the index reads and the short-history ancestry checks answer in process and run git only where that read cannot answer as git would. Keep the commit count, since CountCommits still runs git."
  - id: F10
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/gitrepo/push_test.go#TestHasUnpulled
    summary: "No test reaches the walk limit's hand-off to git in reaches: a break that answers false at inProcessWalkLimit makes HasUnpushed report nothing to push on a long unpushed history, and a skipped push loses work."
    fix: "Add a row to TestHasUnpulled in internal/gitrepo/push_test.go, or to the HasUnpushed case in internal/gitrepo/push_destination_integration_test.go, where HEAD is more than 500 commits away from its upstream. Build the commits in one `git fast-import` or a loop of `git commit-tree` in the fixture. Assert HasUnpushed (or HasUnpulled) answers true. Unverified: that the row still fails when reaches returns (false, nil) at the limit; check by breaking it locally."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/refscan_inprocess.go#readRefValues
    summary: "In a linked worktree git for-each-ref lists that worktree's refs/worktree/ and refs/bisect/ refs, but go-git reads refs/ only through the common dir, so ForEachRef and RefTips answer in process without them."
    fix: "In internal/gitrepo/refscan_inprocess.go, forEachRefInProcess and refTipsInProcess: when r.GitDir() differs from r.CommonDir() and any prefix in perWorktreeRefPrefixes exists as a directory or packed entry under the git dir, answer false so git lists. Or answer false outright for a linked worktree whose git dir holds a refs/ directory."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/refscan_inprocess.go#branchCheckoutsInProcess
    summary: "For a branch checked out in more than one worktree, the code names the first worktree, the main one first, while git's %(worktreepath) names another; a probe with main in the main worktree and in a forced linked one gave the linked path."
    fix: "In branchCheckoutsInProcess, answer false, so git lists, when two worktrees from dotgit.ListWorktrees name the same branch. Remove the doc comment's sentence that the main worktree comes first."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/inprocess.go#commitOf
    summary: "commitOf hands a refs/ name holding a `..` or `.` component to go-git, which cleans the path and resolves it, where git refuses the name; and it ignores refs/replace and grafts, which IsAncestor's doc claims to match."
    fix: "In commitOf, return errAskGit for a refs/ name that fails plainRefPath (already in refscan_inprocess.go, same package). In reachesInProcess, return answered false when the repository holds any ref under refs/replace/ or an info/grafts file under the common dir."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/push.go#headOutsideUpstreamInProcess
    summary: "For an upstream remote with no fetch refspec, UpstreamSHA maps the upstream to refs/remotes/<remote>/<branch>, where git's @{u} fails and HasUnpushed folds to true; the in-process walk can now answer false there and skip a push."
    fix: "In headOutsideUpstreamInProcess, answer false (not answered) unless the branch's remote is configured with at least one fetch refspec that maps its merge ref. Do it by checking the remote's Fetch list inside a readGoGit read before the walk, or by having UpstreamSHA's mapping report that case apart."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/gogit_test.go:407
    summary: "The comment says HasUnpushed is CLI-bound and carries no go-git parity case for that reason; HasUnpushed now answers through go-git on a short history, so the reason it gives no longer holds."
    fix: "In internal/gitrepo/gogit_test.go:407, reword the comment to the reason that still holds, or drop the sentence if none does."
---

### [BLOCKING] The Done-when's halving of the fabric engine's tier1 git calls is not reached

**Location:** `_lym/landing/summary.md` (Design decisions); the diff as a whole.

**Issue:** The board entry's Done-when asks for the fabric engine's tier1 git calls in `lym gate report` to fall by half from 8,418.
`lym gate report --slug git-reads-in-process` gives the newest tier1 `git_calls` for `internal/fabricengine` as 5,422, measured at 15:07:40, after HEAD a9d7915 (15:07:24).
The bar is at most 4,209.
The change description calls the target out of reach, and no `Added after Discussion` entry or ruling accepts that.
Only the run's parent can accept the shortfall, so the class is `decision`.

### [BLOCKING] Repeated literals where a named constant exists

**Location:** `internal/gitrepo/refscan_inprocess.go#branchCheckoutsInProcess`, `reflogFile`; `internal/gitrepo/treereads.go#isPlainPathspec`.

**Issue:** PATTERN-code-conventions asks for one named constant for a name that can go stale, never a repeated literal.
- `branchCheckoutsInProcess` writes `"refs/heads"` and `"refs/heads/"`, although `localHeadsPrefix` is declared in the same package (`refnamespace.go:10`).
- `reflogFile` writes `"HEAD"`, although `commitOf` in the same diff uses `plumbing.HEAD`.
- `isPlainPathspec` repeats the glob set `*?[\` that `refGlobCharacters` names.

### [MEDIUM] The in-process gate admits SHA-256 repositories and ignores git's environment

**Location:** `internal/gitrepo/inprocess.go#readsInProcess`.

**Issue:** `readsInProcess` checks only the wrapper and `extensions.refstorage`.
- In a SHA-256 repository, go-git's `plumbing.NewHash` copies the decoded 32 bytes into a 20-byte hash (go-git `plumbing/hash.go:26-33`).
  `RefTips` and `BranchCheckouts` open no object, so they return cut-down names instead of handing the read to git.
  `dotgit` supports SHA-256 (`dotgit/worktrees.go:332`), so such a repository is within lym's reach.
- A git child inherits every `GIT_*` variable but `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS` (`gitexec/gitexec.go:499-507`).
  The in-process `Files` and `ConflictedFiles` read `.git/index` whatever `GIT_INDEX_FILE` says.
  The ref reads likewise ignore `GIT_NAMESPACE` and the object reads ignore the object directory variables.

### [MEDIUM] refAt folds every git failure into "ref absent"

**Location:** `internal/fabricengine/broadrig_test.go#refAt`.

**Issue:** The old helper returned `""` only for `rev-parse --verify --quiet` exit 1 and failed the test on any other error.
The new one returns `""` for any `*gitexec.GitError` from `VerifyCommit`, which runs without `--quiet` and exits 128 for a missing revision and for a missing repository alike.
A test asserting that a ref is gone now passes when the repository itself is gone.
The `tip` helper in `broadhostmerge_linux_test.go` and `commitFileAt` in `broadsquash_test.go` were moved off `syncGit`, which fails on any error, onto this helper.
No commit carries a `Loosened-Check:` trailer.

### [MEDIUM] The change description's figures and checks are stale or mislabelled

**Location:** `_lym/landing/summary.md#Figures`.

**Issue:**
- The table's after figure for fabricengine, 6,020, is not the current code's.
  The gate report's newest tier1 row, taken after HEAD, gives 5,422.
- The text says the figure was taken before "the last commit", the one that answers an absent ref in the rig, but three commits follow that one.
- The before figures, 7,037 and 3,391, equal the tier2 baselines' `git_calls` in the same report, while the text calls them a tier1 run.
- No figure tells the rig's share of the fall from production code's, which the focus asked about.
- "To check by hand" says the new parity rows have not run, though this round's list of changed tests left unrun is `none`.
- It says each untried case, a SHA-256 repository among them, should fall back to git, which F3 shows is false.

### [MEDIUM] No per-subcommand listing of the git processes

**Location:** `_lym/landing/summary.md#Figures`.

**Issue:** The first Change bullet asks for every git process fabricengine and fabriccli start through gitrepo in a tier1 run, grouped by subcommand.
The writer's census files exist only under `.scratch/census`, and the description gives package totals and a few category counts.

### [MEDIUM] Remaining read subcommands kept on git without a reason

**Location:** `_lym/landing/summary.md#Design decisions`.

**Issue:** gitrepo still runs `rev-list`, `log`, `ls-tree`, `cat-file`, `rev-parse`, `show` and `merge-base` through `runChecked`, the subcommands the second Change bullet names.
The description justifies only the first-parent walks and the porcelain status.

### [MEDIUM] No write sequence batched

**Location:** `_lym/landing/summary.md#Design decisions`.

**Issue:** The fourth Change bullet asks to batch a write sequence where git allows it.
The description says none was batched and names no sequence it looked at.

### [MEDIUM] The gitrepo client-boundary background still says ref and worktree listings run git

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:16`.

**Issue:** The bullet lists "a ref, config or worktree listing, or a commit count" among the reads git answers.
The diff moves the ref listings, the branch checkouts and the unpushed and unpulled checks in process.
The bullet already records the config listing's in-process read, so the repository's own practice puts such a change there.

### [MEDIUM] The walk limit's hand-off to git is untested

**Location:** `internal/gitrepo/push_test.go#TestHasUnpulled`.

**Issue:** Every existing ancestry, unpushed and unpulled test uses a short history, so each now answers in process.
No test drives a history past `inProcessWalkLimit`, so the `errAskGit` hand-off and the git fallback behind it go unexercised.
`HasUnpushed` decides whether a push happens, so a break there loses work: the critical case the test-economy rule admits.

### [LOW] Per-worktree refs missing from the in-process ref listing in a linked worktree

**Location:** `internal/gitrepo/refscan_inprocess.go#readRefValues`.

**Issue:** go-git walks `refs/` through the common dir only, while git's `for-each-ref` in a linked worktree also lists that worktree's `refs/worktree/` and `refs/bisect/` refs.
The fork reproduced it in a scratch repository.

### [LOW] Branch checked out in several worktrees names another worktree than git

**Location:** `internal/gitrepo/refscan_inprocess.go#branchCheckoutsInProcess`.

**Issue:** My probe with git 2.53 printed `main|.../wt2` for `main`, checked out in the main worktree and in a forced linked one.
The code names the main worktree.
The fabric callers test only whether the path is empty (`cleanup.go:343`, `destroy.go:697-705`), so no decision changes, but the read no longer answers as git does.

### [LOW] commitOf resolves names git refuses and ignores replace refs

**Location:** `internal/gitrepo/inprocess.go#commitOf`.

**Issue:** go-git cleans `refs/heads/../heads/main` to a real ref, which git rejects with exit 128 (fork probe).
go-git also ignores `refs/replace/` and grafts.
`IsAncestor`'s doc says it answers as `git merge-base --is-ancestor` does, and the change description concedes the replace-ref gap.

### [LOW] An upstream with no fetch refspec now answers in process

**Location:** `internal/gitrepo/push.go#headOutsideUpstreamInProcess`.

**Issue:** `remoteTrackingRef` maps a remote with no fetch refspec to `refs/remotes/<remote>/<branch>` (`refreads.go:91-93`), where git's `@{u}` fails.
Before this diff that mismatch reached only the equal-tips shortcut.
Now the walk can answer `HasUnpushed` false where git's path folds to true.

### [LOW] Stale reason in a gogit_test comment

**Location:** `internal/gitrepo/gogit_test.go:407`.

**Issue:** The comment's reason, that HasUnpushed is CLI-bound and so has no go-git parity case, no longer holds now that HasUnpushed reads through go-git.

## Rejected

- Affected-set F3 (commit 86b8cb9's message lists a bare repository among the git fallbacks for all six reads): the message is history that the session cannot amend, and the change description states the bare-repository fallback correctly, for branch checkouts only.
- Merge danger's `gitrepo` blast radius: the reads that changed are gitrepo's, and every consumer that breaks reaches them through it, so the one word covers what the diff can break; `two-way` holds, as no record format, config meaning, deletion or push changes.
- The rig's `headBranch` and `syncIsAncestor` reading through gitrepo: neither reads a method the diff changes in a way it then checks against itself. `CurrentBranch` is unchanged, and `IsAncestor`'s in-process answer is pinned against git by the gitrepo parity and integration tests, so the fabric assertions keep an independent check. The loosening that does exist is F4.

## Focus departures

- Directive: "Parity of the index reads (`merge.go`, `treereads.go`): settle whether `Files` and `ConflictedFiles` match git for split or sparse indexes, unknown extensions, submodules, case-folding or unicode-normalising config, and pathspec forms `isPlainPathspec` accepts."
  Split and sparse indexes, unknown extensions, submodules and the accepted pathspec forms were settled: go-git refuses the lower-case `link` and `sdir` extensions, so git answers.
  Case-folding (`core.ignorecase`) and unicode-normalising (`core.precomposeunicode`) config were not driven against real git this round; the run is on Linux, where precomposition does not apply.
