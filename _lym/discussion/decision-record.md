## Goal

```markdown
## What was seen

On 2026-12-22 a run in the scribe hub, `docstrings-say-what-not-how`, stood at Describe with Code-Review done.
Its orch ran `lym loom decision rule` five times with `--by parent`, each call asking the writer for a change to the work.
lym recorded all five and named the strands `describe` and `describe-review` under `notified`.
Neither agent can edit the work, and the row goes back to no writer, so the rulings could only mislead.

`decisionRuleVerb` in `internal/loomcli/ruling.go` checks that the run's scope is closed, and never which row the run stands at.
Its notice ends in "Act on it as your parent's instruction", whoever receives it.

The operator's rule: once Describe starts nothing can be changed, and feedback from there on is a new task.

## Idea

- At the Describe row, `decision rule` refuses and names the way forward: a new task on the board for a change to the work.
  The verb cannot tell from the text whether a call asks for a change, so the row decides.
- A call that asks for no change, such as accepting a gap, needs a way through, such as a flag that says so.
  It is recorded without a notice to Describe or Describe-Review.
- PR-Review has fixers that can act on a ruling, so the refusal does not reach that row.
- The orch's instructions on rulings say the same in one place.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - hardener-describe-open-scope-refusal-precedes-row-check (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
