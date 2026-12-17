# Start tenter once for a brokered commit, not three times

A `git commit` from a tented session reaches the host through the git shim and the strand broker.
On the host, the commit started tenter three times:

- once when the broker opened the worktree, to check that the host git policy is approved;
- twice for the same confined `git write-tree` of the index: once to see whether the commit is empty, and once more inside `HostGit.Commit`.

Each tenter start costs about 120 ms, while the git it runs costs about 3 ms, so these three starts were nearly the whole host-side cost.

## What changes

- `fabricengine.OpenHostGitFor(l, kind)` opens the host git for one kind of operation.
  A stage or a commit skips the policy check on open.
  The first confined git run of either one reads and changes nothing,
  so a policy that tenter refuses is refused at that run, with the same refusal text naming the policy to copy and the approve line.
  Every other kind keeps the check.
  `OpenHostGit`, used by the host merge flows and the Webster reset, and `OpenHostRecordsGit` keep the check unchanged.
- The broker's git handler opens the caller's worktree with `OpenHostGitFor`.
- A host commit writes its tree once and commits that tree.
  `HostGit.Commit` keeps its signature for the merge flow.
  It now writes the tree and hands it to a new `commitTree`, which `runHostCommit` calls with the tree it already wrote.
- `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` checks the new refusal path:
  with the policy installed but not approved, a commit opened through `OpenHostGitFor` answers exit 1 with the policy refusal, and the own branch does not move.
- The `internal/gitshim` and `internal/fabricengine` package docs state the new cost and why a stage or a commit skips the check.

## Figures

These were measured on Neve, as the median of 20 runs each, with a real tenter under the approved host git policy on a test hub.
Each run was one-file commits through the host-side calls the broker makes: open, read the facts, run the commit, close.

| Step | Before | After |
|---|---|---|
| open + facts + run + close | 393.7 ms | 140.2 ms |
| open | 130.4 ms | 0.1 ms |
| read the commit's facts | 2.0 ms | 1.9 ms |
| run the commit | 259.8 ms | 138.7 ms |
| one tenter start of `true` | 119.7 ms | 139.9 ms |
| one confined `git write-tree` | 133.5 ms | 139.8 ms |
| one plain `git write-tree` | 2.5 ms | 2.6 ms |
| a plain `git commit -q -m`, for reference | 3.5 ms | 3.7 ms |

These figures cover the host side alone.
They leave out these steps:

- the shim's own steps inside the tent: its `rev-parse` and `git config` lookups and the repository's commit hooks;
- the socket round trip to the broker;
- the broker's placement reads before it opens the worktree: the tmux pane listing, `git worktree list`, the identity records and the config reads.

They do not measure the whole brokered commit or the hooks.
The 201 ms the shim's package doc records for a whole brokered commit came from a different setup, so it does not compare with these figures.

## Design decisions

- **The confined `write-tree` stays.**
  The index and the worktree's admin dir are files the tented session can write.
  The host git policy confines every git run that reads them, and this change leaves that boundary as it is.
  The one tenter start around that run is now nearly all of the host's cost.
- **The policy check moves, it is not dropped.**
  Only the stage and the commit skip it, because their first confined run is a read: `ls-files` of the gitlinks, the ignore check or `write-tree`.
  An unapproved policy still refuses before anything changes.
  A reset moves the branch before its first confined run, so it keeps the check, and so do the merge and records flows.
  One difference remains: the check ran under a time limit, and the confined run that now refuses has none.
- **Candidates not taken, and why:**
  - One broker round trip for the stage and commit of `commit -a`:
    the repository's hooks run inside the tent between the stage and the commit, and they must see the staged index.
  - The facts read in process, and the floor and reflog read only for a reset:
    this is already the case, and reading a commit's facts takes 2 ms.
  - The walk for nested repositories only on `add`: this is already the case.
  - Keeping the own branch between calls: its read is part of the 2 ms above.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
