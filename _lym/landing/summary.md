# landing: share and serve in process more of Finalize's git reads

A landing `Finalize` starts many git processes, several of which read the same commits again.
This change shares some of those reads and answers others in process.
Writes, merges and pushes still run git.

- `Finalize` lists the changed paths of two full commit names once and reuses the answer.
- `gitrepo.ChangedPaths` diffs the trees of two commits through go-git
  when there is no filter and every pathspec is plain.
  git answers the other queries, and those the in-process read cannot answer as git would.
- `gitrepo.MergeTree` keeps git's answer for two full commit names of one repository.
- `ReadParentTips` and `HeadHoldsCommitsNotIn` use ancestry checks, which run in process on a short history,
  in place of commit counts and listings that run git.

## Design decisions

- Kept `MergeTree` answers are process-wide, so every caller reads them, not only `Finalize`,
  the parent-merge check in `internal/websterengine` among them.
  The commits fix the merged content, but a change to the repository's merge config or attributes
  during a running process is not seen by a kept answer.
- The merge base is still read at each step, in process.
  It is taken from `HEAD`, which `Finalize`'s parent merge moves, so keeping it for a whole `Finalize` would be wrong.

## To check

- The git processes started by `internal/loomcli`'s integration tests fall far less than the 1,000 aimed for.
  They measured 4,721 and 4,718, with the second parent-tip ancestry check running for every tip.
  The starting figure of 5,058 was not measured on this change's base, so the fall of about 340 is approximate.
- Parent-tip classification in `runParentTips` (`internal/fabricengine/parenttips.go`):
  the second ancestry check runs only for a local tip that is not behind.
  On a history past the in-process walk limit, a diverged tip, or a tip ahead by at least that limit,
  starts two `git merge-base` processes where one `rev-list` ran before.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
