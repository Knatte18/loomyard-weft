## Goal

```markdown
## Seen (operator, 2026-11-28)

When a run place frees, dobby walks the board's tasks in their stored order and starts the first released one nothing holds (`startReady` in `internal/dobbyengine/starts.go`).
When a task was released plays no part, and the board shows no order: nobody can see which task starts next.
The only way ahead of the others is a front task.

## Idea (operator, 2026-11-28)

- Released tasks form a queue ordered by release time; dobby starts the oldest ready one first.
- The board shows each released task's place in the queue.
- The operator, or the orch on the operator's word, can move a task in the queue.
- A held task keeps its place: when its dependencies are done it is the next to start once a run place frees, never sent to the back.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - new-task-release-stamp-untested (class design, severity MEDIUM, open in rounds 1)
  - queue-move-guard-admits-non-orch-agents (class design, severity MEDIUM, open in rounds 1)
  - released-replay-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
