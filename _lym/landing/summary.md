# Warn when a task asks its run for a worktree on another hub

A task session is refused `lym fabric add` and `lym fabric remove` on another hub, a sandbox hub included.
Nothing said so when the task was written, so a run met the limit only when it tried, and then waited for the orch.

The warning a board write gives on a task body that names steps a run is refused now also names
"adding or removing a worktree on another hub (a sandbox hub included)".
It appears when one paragraph names another hub and either asks for a worktree to be made or removed, or names one of the two commands.
As for the other steps, the warning tells the writer to move the step to those the operator or the hub orch takes before the run starts.

Closes #563

## Design decisions

- What a task session may do is unchanged: the guard on the `lym fabric` verbs still refuses both commands.
- The step's name itself says that a sandbox hub is included,
  because the same warning lists what a run may do on a sandbox hub its own hub lists.
- The check reads wording, as it does for the other steps.
  It can warn on a body that only describes such a step, it misses a hub given only by its short name, and it never refuses the write.

## Merge danger

**Door:** two-way
**Blast radius:** board
