# Answer a landing's repeated git reads in process or once

A landing's Finalize used to start a `git` process for many reads it repeats:
the paths changed between two commits, the merge-tree conflict check and the classification of the parent's tips.
This change answers those reads in process where go-git answers as `git` would, and asks `git` once where it must.
Writes, merges, fetches and pushes stay `git` processes.

## What changes

- `gitrepo.ChangedPaths` diffs the trees of two commits in process when the query has no filter and only plain pathspecs.
  `git` answers a filter, a glob or magic pathspec, a tree or abbreviated revision,
  and a repository with replace refs.
  Like the other in-process reads, it also asks `git` for a wrapped handle,
  a ref backend other than files, and an environment that redirects what `git` reads.
- `gitrepo.MergeTree` keeps `git`'s answer for two full commit names of one repository for the life of the process.
  The cache holds at most 256 answers and is emptied when it fills.
- The fabric engine classifies a parent branch against its upstream with two ancestry checks in place of a commit count.
  `HeadHoldsCommitsNotIn` uses one ancestry check.
  Both run in process on a short history.
- Finalize keeps the changed-path answer for each pair of full commit names it is asked about.
  Its two pre-landing change checks ask for the same pair, so the second is answered from memory.
- The `gitrepo` package doc and `pattern/PATTERN-gitrepo-client-boundary.md` list the changed-path read
  among the reads that answer in process.

## Design decisions

- **Fall back, never approximate.**
  The in-process diff sorts paths bytewise, which is `git`'s order for two trees.
  A new `TestParity` step checks its answers, in order, against `git diff --name-only`
  over edits, deletions, a mode change, a file replaced by a directory, and several pathspecs.
- **Kept answers are keyed by commits, never by names.**
  The merge of two commits and the paths between them are decided by the commits.
  A kept answer therefore stays true however refs move.
  A change to the repository's merge config or attributes during the process is not seen by a kept merge-tree answer.
- **Fetches stay.**
  The parent sync fetches, and the parent pair's fast-forward fetches again right after.
  Both are kept, since a fetch writes remote-tracking refs.
- **The merge base needed no change.**
  It already reads in process, and Finalize already keeps the one it read before its merge.

## To check

- **The git process target is not shown to be met.**
  On this branch, the git census of `internal/loomcli` at tier1 counted 4,721 `git` processes in one run
  and 4,718 in a second, neither with a failure.
  The second run split them into 2,857 marked as fixture setup and 1,861 from other code.
  The aim was a fall of at least 1,000 from an earlier count of 5,058.
  That count was not taken on this change's base, so the fall this change alone gives is not measured.
  The census still counts 315 `rev-list`, 146 `status` and 127 `fetch` processes from production code.

## Merge danger

**Door:** two-way
**Blast radius:** `gitrepo`
