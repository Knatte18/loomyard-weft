# Let the tackler judge a stop at a detached chain commit

A landing batch is gated in the leader's task worktree, with HEAD detached at the chain commit.
When the leader was killed there after the gate rewrote a tracked file, the resume halted at Finalize.
The tackler then refused to judge that stop, because its worktree snapshot could not name a branch:

```
tackler: the worktree snapshot: gitrepo: HEAD is detached at <sha>, not on a branch
```

`shedworktree.Snapshot` now reads such a worktree and records an empty branch, with HEAD and the dirty paths as before.
The tackler gets the stop, and the comparison after it still catches a moved HEAD, a checked-out branch or an edited file.

Closes #560

## Design decisions

- Only a detached HEAD with a standing detach marker is accepted, since the landing writes that marker before it detaches.
  A detached HEAD without one still gives the old refusal.
- The arbiter reads the same snapshot, so it can now also judge these stops, including one the tackler hands back.
  Restoring the worktree to its branch would drop a commit made on the detached HEAD.
  `shedarbiter` therefore hands on a resume when the arbiter moved a HEAD it found detached,
  and `loom-fragment-arbiter-fix` tells the arbiter to make no fix there.
- The worktree is not cleaned automatically.
  A dirty detached worktree still halts Finalize until its paths are cleaned; what changes is that the stop is judged.

## Tests

- `TestArbiterSeam_Changes` is now `TestArbiterSeam_ReadsChangesAndSnapshot`.
  It also reads the snapshot on a branch, on a detached HEAD without a marker and on one with a marker.
- `TestCall_Edits` has a new row for a commit on a detached HEAD.

## To check by hand

- No test kills a leader during a batch gate and resumes the run through to the tackler's verdict.

## Merge danger

**Door:** two-way
**Blast radius:** tackler
