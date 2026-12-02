# Projects carry a lane, and the dobby keeps a fast-lane project running

A project entry now takes a `lane` field, and `fast` is its one lane.
The dobby of the worktree that starts a fast-lane project's tasks keeps one run of that project going,
and tells the orch when the project runs dry.
This replaces a hand-kept orch rule with a board setting.

## What changes

- **Board field.**
  `lym board upsert '{"slug":"<project>","lane":"fast"}'` puts a project in the fast lane, and `"lane":""` takes it out.
  Only a project carries a lane, a beam among them; a lane on a task or a note is refused, and so is any value but `fast`.
  A lane change is no scope change, so a run-held project takes it, and the replay merges it as a field.
- **Start order.**
  While a fast-lane project has no run going, its ready tasks go ahead of the rest of the release queue, in queue order.
  When several fast-lane projects lack a run, they take free slots among themselves in plain queue order, one task each;
  once one of a project's tasks starts, its other tasks keep their places in the queue.
  The lane changes only the order: `beam.max_runs`, `beam.hub_max_runs`, the task-limit hold, pauses and refusals all still apply,
  and an open front task still goes first.
  A run going is a listed run of a member task that is not done and whose entry has not ended, or a pass in flight.
- **Dry notice.**
  A fast-lane project with no run going whose released tasks all wait on a dependency, or that has none, runs dry.
  The dobby posts one notice per dry episode naming the project, whose way forward is to propose its next task to the operator.
  The dobby's state record keeps the noticed projects under `dry_lanes`, so a restart posts none twice;
  a project that is no longer dry leaves the record, so its next dry episode is noticed again.
- **Listing and README.**
  `lym board list --text` shows a `lane fast` column on a fast-lane project's row, left out when no project has a lane,
  and a project's facts line in the README names its lane.

## Design decisions

- A project's member tasks are the tasks whose `project` is that project itself; a sub-project's tasks do not count toward it.
- The dobby that owns a lane is the one whose beam starts the project's tasks:
  the project itself while it is an open beam, otherwise the beam above it, or the prime.
  `DobbyTasks` resolves that beam into `TaskView.LaneBeam`, so the engine still reads no board.
- The fast-lane pass is a prefix of the candidate list, not a second loop.
  A task it starts is skipped at its own place by the existing in-flight check,
  so every cap and hold runs through the one start loop.
- A released task held for some other reason than a dependency, such as another machine's ownership or a start refusal,
  keeps its project from reading as dry, since those holds have notices of their own.
- The hub's orch instructions still carry the hand-kept fast-lane rule.
  Those instructions live outside this repository, so they are rewritten to point at the lane field once this lands.

## Tests

- `TestProjectRules_Membership` gains rows refusing a lane on a task and an unknown lane,
  and a case setting and clearing a lane on a run-held project.
- `TestStartReady_FastLane` pins the start order: the first free slot, queue order across projects with one task each,
  a project with a run going keeping queue order, no start past `beam.max_runs`, a project in no lane,
  and another beam's fast-lane project.
- `TestStartReady_DryFastLane` pins one notice per dry episode across a restart,
  none for a project whose released task waits on no dependency, and a new one after a run going ended.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

A board that carries a `lane` key keeps it after a revert, and an older binary keeps it as an unknown key.
A wrong start order would put fast-lane tasks ahead of others, but never past the run caps.
