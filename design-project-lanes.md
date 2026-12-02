# Projects carry a lane, and the dobby keeps a fast-lane project running

`project-lanes` · Note · feature, board, dobby

## Operator decision (2026-12-02)

Lanes such as `fast` become a board feature, so the fast lane is no longer a rule the orch must remember.

## Seen (2026-12-02)

The operator keeps a fast lane: P1 `gate-time-down`, P4 `fabric-core` and P8 `gate-farm` each always have one run going or a task first in the queue.
It lives only as an orch rule in heddle: the orch checks it by hand after each landing,
and the dobby starts the release queue in queue order with no regard to it.
Which projects are in the lane changes over time, but the rule itself does not.

## Idea

- A project carries a `lane` field, set with a board write; `fast` is the first lane.
- The dobby keeps each fast-lane project with one run going:
  when a slot frees, a released task of a fast-lane project whose project has no run going starts before the rest of the queue.
- When a fast-lane project has no released task left, the dobby posts the orch a notice naming it,
  so the orch proposes its next task to the operator.
- `lym board list --text` and the README show each project's lane.
