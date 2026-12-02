# Projects carry a lane; dobby keeps a fast-lane project running

A project can now carry a `lane`, and `fast` is the first lane.
The operator's fast lane used to be a rule the orch kept by hand after each landing, while dobby started the release queue in plain queue order.
Dobby now enforces it: a fast-lane project with no run going has its ready tasks start first, and the orch is told when one has nothing left to start.

## What changes

- **Board field.**
  A project takes `lane` through `lym board upsert`; `"fast"` sets it and `""` clears it.
  Any other value is refused, and so is a `lane` on a task or note, since only a project carries one.
  The field rides the replay table, so a merge keeps it, and a run-held entry takes a lane change as it takes an account change.
- **Display.**
  `lym board list --text` adds a `lane <lane>` column after the project column, left out when no entry has a lane.
  `BriefTask` carries `Lane`, the rendered board's project facts line shows `Lane`, and `docs/overview.md` and the board skill describe the field.
  `README.md` is untouched and does not show the lane.
- **Start order.**
  In `internal/dobbyengine/starts.go`, `startReady` puts the ready tasks of its fast-lane projects ahead of the release queue, in queue order.
  This applies only to a project with no run going, counting runs listed and passes in flight, so one project takes one slot ahead of the queue.
  An open front task still goes first, and the `beam.max_runs`, pause and hold checks apply unchanged.
  The fast lane therefore never starts a run past `max_runs`; it only takes the first free slot.
  When several fast-lane projects lack a run, they take free slots among themselves in queue order.
- **Dry notice.**
  A fast-lane project with no released task that can start, because each waits on an unmet dependency or it has none, gets one notice to the orch naming it.
  The notice goes out while a run of the project is still going, so the orch can propose the next task early.
  `State.DryLanes` records the projects already noticed, so the notice does not repeat until the project has been startable again.
  A failed post is retried at the next tick and logged once per episode.

## Design decisions

- A dobby serves only the fast-lane projects whose member tasks it starts: `TaskView.LaneBeam`, filled by `laneBeam` in `internal/battencli/dobbyreads.go`, names the beam whose dobby owns the project's tasks.
- A task put ahead of the queue also keeps its place further down it.
  Within a tick, a task whose first pass was attempted is skipped on its second appearance, so a failed spawn is not retried in the same tick.
  `TestStartReady_FastLaneSpawnRefused` pins that case only; a task refused by the pause, hold or cap checks is weighed again from its queue place.
- Lane is a project field, so the set of projects in the lane can change with one board write while the rule stays the same.

## To check by hand

- The fast-lane rule in heddle is not touched by this change.
  Remove it or rewrite it to point at the `lane` field once this lands.
- Set `lane` to `fast` on `gate-time-down`, `fabric-core` and `gate-farm` after the merge; no existing entry carries one.
- Board skill, queue order and lane: `plugins/ly/skills/board/SKILL.md` documents the `lane` field and the fast-lane start order after a front task; confirm its queue-order paragraph reads right beside the new sentence.
- Dry notice timing: `noticeDryLanes` in `internal/dobbyengine/starts.go` notices a dry project while its last run still goes; confirm that is the wanted moment.
- Same-tick retry: a refused fast-lane start is not tried again from its queue place in the same tick (`tried` in `startReady`); confirm no start is lost by that.

## Merge danger

**Door:** one-way
**Blast radius:** board

The door is one-way because the change persists new keys another binary reads:
`lane` in board entries, and `dry_lanes` in the dobby state file.
The radius reaches past `internal/dobbyengine` into every board upsert through `internal/boardengine` validation and replay,
into `internal/boardcli` list output, and into `internal/battencli` dobby reads.
