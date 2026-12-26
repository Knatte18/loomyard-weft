## Goal

```markdown
Imported from [issue #563](https://github.com/Knatte18/loomyard/issues/563).

A run whose task was a trial in the sandbox hub needed a throwaway worktree there.
`lym fabric add` and `lym fabric remove` refuse a task session in the sandbox hub.
The task's entry expected the writer to make the worktree, so the run found the limit only at run time and waited for the orch.

To do: state the limit where a board entry is written, so that no entry asks a run for it.
`internal/boardengine/outsidesteps.go` already tells an entry's writer what a run may do on a sandbox hub.
Letting a task session add and remove sandbox worktrees widens what a run may do, so it is not part of this task.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - worktree-step-phrasing-gaps (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
