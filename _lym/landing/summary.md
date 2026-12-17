# Start tenter once for a brokered commit, not three times

A `git commit` from a tented session reaches the host through the git shim and the strand broker,
and should stay synchronous while costing far less than it did.
On the host, the commit started tenter three times:

- once when the broker opened the worktree, to check that the host git policy is approved;
- twice for the same confined `git write-tree` of the index: once to see whether the commit is empty,
  and once more inside `HostGit.Commit`.

Each tenter start costs far more than the git it runs, so these starts were nearly the whole host-side cost.

## What changes

- `fabricengine.OpenHostGitFor(l, kind)` opens the host git for one kind of operation.
  A stage or a commit skips the policy check on open.
  A policy that tenter refuses is refused at the first confined git run of either one,
  with the same refusal text naming the policy to copy and the approve line.
  Tenter does not start, so that git never runs and nothing changes.
  Every other kind keeps the check.
  `OpenHostGit`, used by the host merge flows and the Webster reset, and `OpenHostRecordsGit` keep the check unchanged.
- The broker's git handler opens the caller's worktree with `OpenHostGitFor`.
- The broker's served-log line adds the stderr of any git operation that exits non-zero.
- A host commit writes its tree once and commits that tree.
  `HostGit.Commit` keeps its signature for the merge flow.
  It now writes the tree and hands it to a new `commitTree`,
  which `runHostCommit` calls with the tree it already wrote.
- `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` checks the new refusal path:
  with the policy installed but not approved, a commit opened through `OpenHostGitFor` answers exit 1 with the policy refusal,
  and the own branch does not move.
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
- the broker's placement reads before it opens the worktree: the tmux pane listing, `git worktree list`,
  the identity records and the config reads.

## Design decisions

- **The confined `write-tree` stays.**
  The index and the worktree's admin dir are files the tented session can write.
  The host git policy confines every git run that reads them, and this change leaves that boundary as it is.
  The one tenter start around that run is now nearly all of the host's cost.
- **The policy check moves, it is not dropped.**
  Only the stage and the commit skip it:
  nothing of theirs changes before their first confined run, which is `ls-files` of the gitlinks, the ignore check or `write-tree`.
  An unapproved policy so still refuses before anything changes.
  A mixed or hard reset that moves the branch does so before its first confined run, so resets keep the check,
  and so do the merge and records flows.
  Three differences remain:
  - the check ran under a time limit, and the confined run that now refuses has none;
  - for a commit, an admission refusal now comes before the policy refusal;
  - the policy refusal of a commit reaches the shim as a git answer, without its former `git: ` prefix.
- **Candidates not taken, and why:**
  - One broker round trip for the stage and commit of `commit -a`:
    the repository's hooks run inside the tent between the stage and the commit, and they must see the staged index.
  - The facts read in process, and the floor and reflog read only for a reset:
    this is already the case, and reading a commit's facts takes 2 ms.
  - The walk for nested repositories only on `add`: a commit of an index already staged runs no walk, as before.
    Every stage walks, including the one `commit -a` forwards, which covers the whole worktree,
    and so does a records commit with pathspecs.
  - Keeping the own branch between calls: its read is part of the 2 ms above.
  - One git process for the commit:
    the host still runs the confined `write-tree`, and then plain git for `commit-tree`, the ref move and the commit line.
    A plain git run takes about 2.5 ms against about 140 ms for the one tenter start, so merging them saves little.
  - Logging after the answer: the broker still writes its served-log line before it returns the answer.
    The cost of that line was not measured, so this change leaves it.
  - Keeping the nested-repository walk's answer until the worktree changes: every stage still walks, that of `commit -a` included.
    These figures cover commits of a staged index alone, which run no walk, so the walk's cost was not measured.

## To check by hand

- The whole brokered commit and its hooks were not measured step by step, before or after (the Figures section above).
  A `git commit -m` of one changed file through the shim and the broker, with the hooks timed apart, would show both.
- `internal/gitshim/doc.go` gives 201 ms for a whole brokered commit and then 394 ms to 140 ms for the host's part,
  from a different setup.
  Check that its wording keeps a reader from comparing them.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
