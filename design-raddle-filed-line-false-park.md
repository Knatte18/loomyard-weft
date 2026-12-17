# Raddle filing line claims a parked task when none is

`raddle-filed-line-false-park` · Task · bug, loom · draft

Depends on: [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md)

## Seen

The raddle filing line in `internal/loomshed/raddlefile.go` always says "every filed task is released, bar one under a park",
whether or not any filed task stands under a park.
For autonomy-full-module (2026-12-17) none of the five filed tasks was parked, and the orch relayed the clause to the operator as a fact once before.

## Idea

Name the parked tasks in the line, and leave the clause out when none is parked.
