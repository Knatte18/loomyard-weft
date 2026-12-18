# Abandoning a paused or cancelled run no longer hangs on waits

Two waits made it slow to abandon a run held at an agent's question.

**`lym fabric remove` on a paused run.**
A paused pair skips the quiet wait.
The removal then waits for the pair's run lock before it ends the pair's processes.
That wait ran its full two-minute bound before it judged the lock's holder.
Under a pause, with no parent lock record naming the pair, the holder always passes at that point.
A step waiting on its interrupted agent therefore made the removal hang for minutes, though it was going to pass.
`awaitRunLockOrPass` now judges the holder on its first probe.
A holder that passes, paused or waiting at the network gate, passes at once.
Only a holder that would be refused is waited for.
`lym reed down` shares this wait and gains the same behaviour.

**`lym batten cancel <slug> --remove`.**
The cancel removed the pair, which hands its origin steps to a detached teardown child that holds the slug's teardown lock.
It then discarded the task branch through a second teardown child.
That child waited up to the teardown wait for the same lock, so the cancel blocked until the first child's pushes ended.
The removal now carries the discard itself.
`pairteardown.Request.DiscardTaskBranch` routes to the new `Topology.RemoveDiscardingTaskBranch`,
which sets `DiscardTask` on the removal's remote job.
The holder of the lock runs the discard last, under the lock it already holds,
once the job and its follow-up ran with no failure that stopped them.
When the removal handed its remote steps off, the cancel returns without probing origin or discarding.
When the removal ran with no hand-off, the cancel discards the branch itself, as before.
That covers a review pair removed locally and a pair of which nothing was left.

## Design decisions

- A failed discard in the child is one more failed step of the remote teardown.
  It is logged, mailed with the remote steps' notice, and keeps the pending-teardown record,
  whose way forward is the cancel's own re-run.
  That re-run finds the pair gone and discards the branch in process.
- The child has no topology, so it loads the hub's fabric config afresh for the discard.
- `DiscardTaskBranch` is ignored in local mode.
- A cancel whose removal handed its steps off reports no archive tags, since the child makes them after the cancel returns.
- An unpaused run whose agent sits idle at a question is not yet read as quiet.
  `fabric remove` still waits its quiet bound, then refuses with the way forward to pause the run.
  With the change above, a removal after that pause finishes at once.
  Reading an idle agent as quiet needs the provider-specific pane readings the pause uses,
  which this change leaves for a separate change.

## To check by hand

- On a live hub, pause a run whose writer waits at a question, then run `lym fabric remove <slug>`.
  It should finish in seconds.
- Run `lym batten cancel <slug> --remove` on a run with a task branch on origin.
  It should return in seconds, and the branch should later be archived and gone from origin.

## Merge danger

**Door:** two-way
**Blast radius:** teardown
