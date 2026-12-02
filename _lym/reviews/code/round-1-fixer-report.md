---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F1** (`internal/fabricengine/clone.go`):
  `refStorageIsNotFiles` asks `dotgit.ListWorktrees` and reports `errors.Is(err, dotgit.ErrRefStorage)`; any other error reports false, so the in-process read reports it.
  `checkedOutBranch` reads HEAD through `SymbolicRef("HEAD")` on non-files storage, trims `refs/heads/`, and treats a failure as the detached refusal.
  `remoteBranchNames` lists `refs/remotes/<remote>/` through `ForEachRef` on non-files storage and skips `HEAD`; `refuseUncheckedOutWarpClone` calls it, and a listing error is still swallowed.
  Not tested: a reftable repository needs a git version this review did not establish.
- **F2** (`internal/fabriccore/rewrite.go`, `internal/fabricengine/reflog.go`, `internal/fabriccore/rewrite_test.go`):
  `ClassifyRewrite` takes a `relation` callback returning both directions for `(value, originHead)`, and keeps `isAncestor` for the other pairs.
  The engine passes a closure over `repo.AheadBehind` (`Ahead == 0`, `Behind == 0`).
  The test fakes gained `ancestry`, and the error test feeds a failing `relation`.
  Not red-checked: the fabriccore rows are the existing behaviour rows moved onto the new callback; the error row reaches `relation` on its first call.
- **F3, F4** (`internal/gitrepo/gitreads_integration_test.go`):
  The fixture gains a detached worktree, a detached worktree whose directory is removed, a branch `extra` holding a commit only that branch has, an `.git/info/exclude` entry `cache/` and `cache/x.txt`.
  `Worktrees()` rows now carry `Detached` and `Prunable`, compared after sorting by path.
  `BranchCheckouts` lists `extra`.
  `Commits` gains a `CountCommits` row with `TipRefs` and `HideRefs`, and one with an unknown `Hide` SHA and `IgnoreMissing`.
  `Files` gains an `IgnoredCollapsed` row and the `Ignored` row lists `cache/x.txt`.
  Red-checked through `lym gate test --tier 1 ./internal/gitrepo -- -run TestGitReads`:
  `Prunable` set to false failed `Branches` on the `Worktrees()` row;
  `--directory` swapped for another flag failed `IndexAndFiles` on `Files(IgnoredCollapsed)`;
  `--ignore-missing` swapped for another flag failed `Commits` with git's "bad object" error;
  `TipRefs` dropped from the query builder failed both new `CountCommits` rows (2 against 3).
  Each break was restored and `git diff` showed it empty.
- **F5** (`pattern/PATTERN-gitrepo-client-boundary.md`):
  The pin sentence is its own paragraph after both bullets.
  The `Rule:` line names `gitexec.Run`, or `runChecked` and its kin, and local reads via `readGoGit` and `dotgit` except where the bullets run git.
- **F6** (`_lym/landing/summary.md`):
  The Tests paragraph says no engine test fed the removed parsers, so none was removed.
  `lym loom validate-description` answered `ok: true`.
  The file lives under `_lym`, so it is not in a commit.

Commits: one per finding group (F1; F2; F3 and F4; F5), plus one for the self-check follow-ups (the `extra` branch and the `ClassifyRewrite` doc).
A later commit repaired the gate's comment-format findings:
the `relation` doc in `rewrite.go` is now one sentence per line, and the `refStorageIsNotFiles` doc in `clone.go` is under the line limit.
Both are comment-only changes; `go vet` passes on both packages.

## Self-check

- fix-code-correctness, MEDIUM: the `TipRefs` row passed with `TipRefs` ignored since every ref was reachable from HEAD — fixed as proposed (branch `extra`, count 3, red-checked).
- fix-code-correctness, note: no test for the reftable branch of `checkedOutBranch` or `remoteBranchNames` — deferred, see below.
- fix-consistency, LOW: `ClassifyRewrite` doc said "either function" for three callbacks — fixed.
- fix-consistency, LOW: other `HeadRef` and `BranchNames` callers keep go-git reads without the reftable fallback — deferred, see below.
- fix-consistency, LOW: `clone.go` file header does not name the new helpers — no change; the lens itself gave no finding, each helper has a doc comment.
- fix-proposal: no findings.
- fix-affected-set, LOW: the other `HeadRef` and `BranchNames` callers — deferred, as above.
- fix-affected-set, LOW: `internal/gatecli/green.go:267` and `:269` ask one pair both ways — deferred, see below.
- All four forks returned a report.

## Disputed

None.

## Deferred

- **Reftable tests for F1** (`checkedOutBranch`, `remoteBranchNames`): a test needs a git that supports `--ref-format=reftable`, which was not established here.
  The parent decides whether the tier's git is new enough to add one.
- **Other go-git ref reads without the reftable fallback** (`HeadRef` in `add.go`, `mergeguards.go`, `detach.go`, `landing.go`, `addparent.go`, `reconcile.go`, `loomcli/landingbranches.go`; `BranchNames` in `originreads.go`, `pairparts.go`):
  the review named only the two clone reads, and these predate the change.
  A decision on whether to extend the fallback belongs to the parent, as a board note for a new task.
- **`internal/gatecli/green.go:267` and `:269`** ask one ancestry pair both ways, outside this branch's change set.
  The same applies: a board note for a new task.

## Rulings

None.
