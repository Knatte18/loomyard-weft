# Release triaged tasks in the triage step where the orch has the release

At `full`, a `[dobby triage]` line asked the orch to bundle notes into draft tasks and release none,
since each draft came back as the autonomy module's draft offer.
That offer waits for a quiet window, and at `full` the `release-draft` row gives the release to the orch anyway,
so the second step only delayed it.

## What changes

- A sweep line, or a `[dobby triage]` line where the `darn-from-triage` row gives the bundling to lym,
  asks the orch to release each task it makes in the same step,
  if the `release-draft` row gives the orch the release for every listed note.
  A line of two or more notes also needs that release at the level of the `board.bundled_fixes_project` project,
  since a bundle may move there.
- Each note's item on such a line names what its task waits on:
  the open tasks that share a module label with the note, run or stand released and do not wait on it,
  and the task made from each older note of the line that shares a module label.
- The triage agent still makes drafts and releases none.
  Where the orch has the release for its listing, the `[dobby triage-agent]` line for a settle that made a task
  is posted at once, never batched, and asks the orch to release each task after its waits.
  A line the agent hands on asks the same.
- `role-triage.md` and the `autonomy-kind-triage` stencil say how to settle such a request:
  set `depends_on`, then release, unless the task's body records an operator hold.
  `orch-role.md` sends `[dobby triage-agent]` lines to `role-triage.md`,
  and the `autonomy-kind-notice` stencil has the orch release what such a line asks.
- Lines where the row reads `operator`, and drafts made outside triage, keep the draft offer.

## Design decisions

- One note whose own cell overrides take the release from the orch keeps the whole line on the draft offer.
- A task that stays in a project other than a done project, a beam or the bundled-fixes project is left a draft,
  because the draft offer releases it with its project.
- A note waits only on older notes of its line.
  A cycle that can still arise, for instance through a bundle, is dropped by the orch when it writes the waits.
- The agent's waits and whether the orch releases its tasks are read when the agent starts,
  and stored as `Waits` and `Releases` on `TriageAgentState`,
  because the notes it turns into tasks are no longer read as notes once it ends.
  The instructions have the orch add the waits on tasks released since.
- Reading the notes now loads the board config from the dobby's worktree layers for the label vocabulary,
  so a config that does not load fails that read, including at levels where the line only asks for proposals.
- The dependency-edge walk moved from `internal/autonomyengine` to `boardengine`
  (`Dependencies.WaitEdges`, `Reaches`), so the draft offer and the triage notes share it.

## To check by hand

- Check that the triage agent's drafts no longer wait for the draft offer at `full`
  where the orch has the release for its whole listing, under the conditions above;
  elsewhere they still do.
  See `startTriageAgent`, `settleTriageAgent` and `triageHandOnLine` in `internal/dobbyengine/triageagent.go`,
  step 5 of `beam-template-triage-agent.md`, and `role-triage.md`.
- A live triage at `full`, from the posted line through the orch's `set-deps` and release, has not been run.

## Merge danger

**Door:** two-way
**Blast radius:** triage
