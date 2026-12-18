# Stop `fabric remove` and `batten cancel` hanging on a held run

Abandoning a run that was paused, or that waited at a writer's question, could hang or take most of a minute.
On a paused run, `lym fabric remove` waited out its bound on a run-lock holder it would let pass anyway.
An unpaused run at a question was not read as quiet at all.
`lym batten cancel <slug> --remove` blocked on a second background child that needed the first one's lock.

## What changes

- A run-lock holder that passes now does so at once.
  One passes when it is waiting at the network gate,
  or when a pause stopped the agents and no parent lock record names the slug.
  Any other holder still gets the bounded wait and is refused if it remains.
  This applies to `lym reed down` as well as to removal.
- `lym fabric remove` now also treats a pair whose agents are idle at a question as quiet.
  It can end a run that is waiting for an answer without pausing it first.
  A parent lock record naming the slug still keeps a run-lock holder from passing.
- `lym batten cancel <slug> --remove` returns once the local removal is done.
  The background child that runs the remote teardown now archives and deletes the task branch as its last step,
  whether or not the branch's work landed, as the cancel did itself before.

## Decisions to know

- "Idle at a question" means at least one agent is asking, or ended its turn without its run's output files.
  Every other agent must be dead, or be a loom driver that has parked or only waits on background work.
  A session state that cannot be read keeps the wait.
- Only `lym fabric remove` reads a question as quiet (`Request.QuietAtQuestion`).
  `lym reed down` does not.
- When the cancel hands the discard to the child, its `archive_tags` is empty, since the tags are made after it returns.
- The discard is skipped only when a failure stopped the remote job.
  A delete on origin that reached the repository and failed does not stop the job, so the discard still runs.
  A failed discard is mailed with the remote steps' notice and names the cancel to run again.

## To check by hand

None of these was run against a live hub.

- Run `lym fabric remove <slug>` on a run whose writer is idle at a question, and on a paused run.
  Both should finish in seconds.
- Run `lym batten cancel <slug> --remove` and check that it returns without waiting on origin,
  and that the task branch is afterwards archived and deleted, locally and on origin.
- The teardown child's task-branch discard (`internal/fabricengine/remoteteardown.go`) deletes a branch on origin.
  Its test runs the discard in process, so check it from a real detached child.

## Merge danger

**Door:** two-way
**Blast radius:** teardown
