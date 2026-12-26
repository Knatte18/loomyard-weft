# Let the tackler judge a stop at a detached chain commit

A landing batch's gate runs in the task worktree, detached at the chain commit.
A run that stops while HEAD is still detached there, such as a leader killed during that gate after it rewrote a file,
could not be judged by the tackler: reading the worktree snapshot failed with `HEAD is detached at <sha>, not on a branch`.

`shedworktree.Snapshot` now accepts a detached HEAD when a detach marker stands, and records it with an empty branch.
A detached HEAD with no marker is still an error.

The arbiter reads the same snapshot, so it can now be spawned over such a worktree too.
No branch would hold a commit made there, so:

- the arbiter's instructions tell it to make no fix on a detached HEAD, and to name the worktree's state in its verdict instead;
- if a detached HEAD has moved since the arbiter was spawned, a `resume` is handed on with cause `precondition`.

Closes #560

## Merge danger

**Door:** two-way
**Blast radius:** recovery
