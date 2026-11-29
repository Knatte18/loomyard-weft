---
round: 2
focus:
  - "internal/boardengine/queue.go#MoveInQueue with internal/boardengine/taskguard.go: which sessions may move a queued task? Drive an operator shell, an orch, a run agent and a slug-free prime agent such as board-tidy against the goal's rule that the operator, or the orch on the operator's word, moves a task, and check that the command help, package docs and refusal text agree with the code."
  - "internal/boardengine/queue.go#stampReleases and its callers, including internal/boardengine/store.go#MergeTasks and the promote and rename paths in board.go: does every way a task becomes released set, keep or clear the release stamp so that it holds its queue place, and does a test fail if each branch breaks?"
  - "internal/boardengine/replay.go and replay_test.go: does a release or a queue move replayed onto origin land, and is a clash on the released field handled and tested?"
  - "internal/boardengine/queue.go#queueTime, queueStamps and checkMovable: how do tasks with neither a release stamp nor a created date order and move, what do moves stamp relative to now, and does each refusal name a way forward that works for the entry it refuses?"
  - "plugins/ly/skills/board/SKILL.md, contracts/orchrole/orch-role.md and _lym/landing/summary.md: do they describe the queue verb, the queue field, the list columns and the effect on a hub with mixed binaries as the code behaves?"
---
