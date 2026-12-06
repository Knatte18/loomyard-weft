## Goal

```markdown
## Seen (orch, 2026-12-06)

- Every time the arbiter settles a review escalation after a task's scope closed, it files its ruling as a board note titled `Decision for <slug>: <the whole ruling>`, with the type label `enhancement` and no project.
- These notes are no work: each records a call on one running run, and the orch removes it by hand after the run lands.
  On a busy afternoon five of them stood in P0 at once, each with the whole ruling as its title.
- The board note is the way forward the closed-scope refusal of `lym loom decision add` names (`internal/loomshed/darnwrite.go`, `internal/orchengine/prompt.go`'s `DecisionNoteTitle`),
  since the decision record takes no new entry once the scope closed.

## Operator decision (2026-12-06)

Arbiter rulings never reach the board. They stay with the run:

- The arbiter records its ruling on the run itself, in the decision record or a ruling section beside it,
  also after the task's scope closed; the run's agents and reviewers read it there.
  Its `verdict.yaml` under the run's shed directory already holds the verdict.
- Only a ruling's follow-up, work the run does not do, reaches the board:
  as an ordinary note in the task's project, titled by the work, with the module labels of what it changes.
- The parent orch's own closed-scope calls follow the same route; no `Decision for <slug>:` note is filed by anyone.
- The run's change description names each ruling it received, so the landing keeps the record.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F12 (class decision, severity LOW, open in rounds 1)
  - arbiter-verb-ruling-path-untested (class design, severity MEDIUM, open in rounds 1)
  - escalation-brief-answer-route-board-note (class consistency, severity MEDIUM, open in rounds 1)
  - parent-review-way-forward-board-note (class consistency, severity MEDIUM, open in rounds 1)
  - replace-drops-rulings-at-finalize (class design, severity MEDIUM, open in rounds 1)
  - rubric-omits-rulings-section (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
