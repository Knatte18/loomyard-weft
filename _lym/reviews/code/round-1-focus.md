---
round: 1
focus:
  - "internal/boardengine/park.go and its callers in queue.go, runlock.go, task.go: does every path that releases a task (set-status, upsert, replay, queue) refuse under the task's own park and a parked project's, and does an agent session's write that parks or lifts a park get refused while the operator's passes?"
  - "internal/dobbyengine/starts.go, triage.go and internal/beamcli/dobbyintake.go: does dobby start no run for a released task under a park, and does full-autonomy triage skip every parked note, not only bug notes?"
  - "internal/boardengine/store.go and merge.go: is the move of the merge helpers behavior-preserving, with no logic changed besides the move?"
  - "internal/boardcli/text.go and cli.go: does `lym board list --text` show the park on the row, and do the JSON fields parked and parked_by carry the reason as the goal asks, for both tasks and projects?"
  - "internal/boardengine/park_test.go and the dobbyengine test edits: do the tests respect test economy, and does any pre-existing assertion get loosened?"
  - "Board record format: does the new parked field round-trip through replay and older records without a format break another binary reads, and does the change description's merge danger call match?"
---

Seed focus from the decision record's Goal: the park must hold release and runs, be operator-only, and show in the list.
