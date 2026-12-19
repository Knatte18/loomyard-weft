---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#To check
    summary: The board entry's Done-when, a fall of at least 1,000 in the tier1 git census of internal/loomcli from 5,058, is not met; the branch measures 4,721 and 4,718, and the 5,058 baseline was not taken on this change's base.
    fix: "The bar is a census of at most 4,058 git processes in `internal/loomcli` at tier1, taken from 5,058; the branch's own figure is 4,721 (and 4,718 on a second run), so 663 more are needed. The change description names the remaining production-code processes as 315 `rev-list`, 146 `status` and 127 `fetch`; fetches write remote-tracking refs and stay, so even removing every `rev-list` and `status` (461) leaves the bar unreached, and no candidate site among them was verified to be removable. The 5,058 baseline also needs a census at the merge base `01ccb3803fec`, which the fixer cannot take. Defer to the run's parent with two choices: accept the reachable fall as it stands (record the ruling and keep the change description's `## To check` entry), or keep the bar and name the further reads, such as Finalize's remaining `rev-list` and `status` callers or the 2,857 fixture-setup processes, that a follow-up must cut to reach it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/parenttips.go:60
    summary: readAncestry always runs both IsAncestor checks, though ParentTipsRule reads Ahead only when Behind is false; past the 500-commit in-process walk limit a behind tip pays a needless walk and git fallback, and diverged tips start two merge-base processes where AheadBehind started one rev-list.
    fix: "In `runParentTips`'s `readAncestry` (`internal/fabricengine/parenttips.go`), compute `ahead` with the second `repo.IsAncestor(facts.Upstream, facts.Local)` only when `behind` is false, leaving `ahead` false otherwise; keep setting `facts.BehindRead, facts.AheadRead = true, true`, since `ParentTipsVerdict` returns `ParentBehind` before it reads `Ahead`. Adjust the inline comment above `readAncestry` to say the second check runs only for a tip that is not behind. In `_lym/landing/summary.md`'s `## Design decisions` or `## To check`, state that diverged tips on a history past the in-process walk limit still start two `git merge-base` processes where one `rev-list` ran before."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gitrepo/merge.go:373
    summary: The goal asks for each Finalize's conflict check to be computed once and passed down, but the diff keeps MergeTree answers process-wide for every caller, including webster's parentMergeRejection and fabricengine's mergeChangesNothing, so a merge config or attributes change during a long-lived process is missed outside Finalize too.
    fix: "Either name the widening in `_lym/landing/summary.md`'s `## Design decisions` bullet on kept answers, stating that every `MergeTree` caller in the process, not only Finalize, reads kept answers and naming the webster parent-merge check among them, so the parent can rule on it; or move the keeping out of `gitrepo.MergeTree` into a Finalize-scoped seam in `internal/landingshed`, as `changedPathsOnce` does for changed paths, and drop the cache, its doc lines in `internal/gitrepo/merge.go` and the `internal/gitrepo/doc.go` sentence that describes it. The first is the smaller change."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize_reads.go:19
    summary: The goal asks for the merge base to be computed once per Finalize and passed down, but strayLymStop, autorunStop and readMergeBefore each still read it through their own MergeBase call; the change description's claim that it needed no change rests on the read already running in process.
    fix: "In `withSharedReads` (`internal/landingshed/finalize_reads.go`), also wrap `deps.MergeBase` so a Finalize reads each ref's merge base once: keep the answer per ref string for the life of the Deps, return a failed read unkept, and return nil for a nil seam, as `changedPathsOnce` does. Unverified: whether a ref's merge base can change between Finalize's steps once its parent merge moves the task branch, which would make a per-Finalize keep wrong; read `readMergeBefore` in `internal/landingshed/parentmerge.go` and `BranchPoint` first, and if the answer can change within one Finalize, instead amend the change description's `The merge base needed no change` bullet to say it is read once per step, in process, and why it is not kept."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/doc.go:35
    summary: The package doc says the changed paths of two commits are read by diffing their trees unless a filter or a pattern is asked for, leaving out the other cases git answers, a revision that is not a full commit name, HEAD or a full ref name, and a repository with a replace ref.
    fix: "Reword the sentence in `internal/gitrepo/doc.go` to: `The paths that differ between two commits are read by diffing their trees, unless a filter, a pattern or a revision other than a full commit name, HEAD or a full ref name is asked for, or the repository has a replace ref.`"
---

### [BLOCKING] The git census target is not met

**Location:** `_lym/landing/summary.md#To check`

**Issue:** The board entry's `## Done when` asks the tier1 git census of `internal/loomcli` to fall by at least 1,000 processes from 5,058.
The change description reports 4,721 and 4,718 on this branch, a fall of at most 340, and says the 5,058 figure was not taken on this change's base.
No commit message of the range carries a census figure.
The remaining production-code processes the description names cannot close the gap of 663 even if every `rev-list` and `status` went, and fetches must stay.
Whether to accept the shortfall is the parent's ruling.

### [MEDIUM] Parent-tip classification runs an ancestry check its rule never reads

**Location:** `internal/fabricengine/parenttips.go:60`

**Issue:** `ParentTipsRule` reads `Ahead` only when `Behind` is false (`internal/fabriccore/parenttips.go:112-115`), yet `readAncestry` runs both `IsAncestor` calls on each read.
`IsAncestor` answers in process only within `inProcessWalkLimit` (500) commits and runs `git merge-base --is-ancestor` past it (`internal/gitrepo/ancestry.go:45-67`).
On a long history, a behind tip now walks 500 commits and starts a git process for an answer nobody reads.
Diverged tips start two git processes where `AheadBehind` started one.
The facts and errors match the old read in every case; only the cost rises.

### [LOW] The merge-tree answers are kept process-wide, past the Finalize the goal names

**Location:** `internal/gitrepo/merge.go:373`

**Issue:** The goal asks for the conflict check to be computed once per Finalize and passed down.
The cache in `gitrepo.MergeTree` serves every caller in the process, including `parentMergeRejection` in `internal/websterengine/gitwrap.go:223` and `mergeChangesNothing` in `internal/fabricengine/dirtiness.go:63`.
The `MergeTree` doc admits that a kept answer misses a merge config or attributes change, but the change description does not say the widening reaches beyond Finalize.

### [LOW] The merge base is still read at each step

**Location:** `internal/landingshed/finalize_reads.go:19`

**Issue:** `strayLymStop` (`internal/landingshed/straylymdirs.go:52`), `autorunStop` (`internal/landingshed/autorun.go:85`) and `readMergeBefore` each read the merge base through their own `deps.MergeBase` call.
Each read runs in process and starts no git process, so the cost is small, but the goal's "once and pass them down" is not built for the merge base.

### [NIT] The package doc's list of changed-path fallbacks is short

**Location:** `internal/gitrepo/doc.go:35`

**Issue:** `changedPathsInProcess` also hands git a tree or abbreviated revision, a short branch name and a repository with a replace ref.
The package doc names only a filter or a pattern.

## Rejected

- Commit `b93169e8`'s message says the change checks, the merge judgment and the gate narrowing ask for the same pair, where only the two change checks do (code-affected-set, LOW): a commit message cannot be amended on this run, and the change description, which is the landing's text, already states it correctly.

## Focus verdicts

- MergeTree's kept answers: not a defect in correctness. Two full commit names fix both trees, so the answer depends only on them and the repository's merge config and attributes, which the doc names. A tree computed inside a tent and handed out later names an object that is gone, but every caller compares the hash or reads `clean` alone, and `tenting.Inside()` is fixed per process in production. A wrapped handle reaches the same key as an unwrapped one on the same common directory; git's answer is the same. The widening past Finalize is F3.
- `changedPathsInProcess`: answers as `git diff --name-only --no-renames --ignore-submodules=none` does for plain pathspecs, bytewise order, mode, type and submodule changes, and a file replaced by a directory. Replace refs, redirected environments, wrapped handles, abbreviated or short names, trees, missing objects and a pathspec on a handle off a checkout root all fall back to git; grafts and shallow boundaries do not change a two-tree diff. The parity step's rows for commits, `HEAD`, a full ref, the same commit and the plain pathspecs reach the in-process side in a plain repository; the step asserts agreement with git, not which side answered, and its name claims no more.
- `runParentTips` and `HeadHoldsCommitsNotIn`: the facts and errors match the replaced reads for equal, behind, ahead, diverged, unrelated and shallow histories. `HeadHoldsCommitsNotIn` starts at most one git process, as before. `runParentTips` does not: F2.
- Scope against the goal: the changed-path set is shared per Finalize, the conflict check is kept process-wide (F3), the merge base is not shared (F4), and fetch, status and the remaining `rev-list` reads still run git (F1).
- Done-when: not met; F1.
- `changedPathsOnce` and `withSharedReads`: the kept answers live as long as the Finalize's Deps and are keyed by full object names, so their lifetime cannot make one stale. Every `fz.deps.ChangedPaths` consumer goes through the wrapper; `newParentGuard` and `newLandingGate` take the raw Deps and read no changed paths. Neither the sharing nor the MergeTree cache has a test that fails if it breaks. A break would cost only git processes, not a wrong answer: two identical commit names fix the merge and the paths. That is no coverage gap the test-economy rule admits, so no finding is raised.
- Repository rules: `pattern/PATTERN-gitrepo-client-boundary.md`, the pinned list in `cmd/lym/gitrepoboundary_test.go` and the `treereads.go` header still describe the changed reads; the `doc.go` gap is F5.
