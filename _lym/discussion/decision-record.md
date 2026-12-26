## Goal

```markdown
Decided by the operator on 2026-12-26.
The project's body holds the whole design this is a part of.

## The goal

- The project's body states the goal and the checks under fixed headings, so each run in its beam reads them in the project record.
- Each check has an id, is a must or a should, and is either a command with an expected result or something to do in the program and see.
- Only the operator changes a check once the goal is approved.
  The orch may accept "as good as" on a should when an independent agent agrees, and that is recorded for the final report.

## The budget

- Typed fields on the project hold it: hours since the approval, runs started and evaluations.
- Code counts them and holds them, not the orch.
- At a limit, running tasks land first and no new one starts; the orch and the operator hear which limit it was.
- The orch makes as many tasks as it wants between two evaluations.

## The approval

- The operator's approval of the goal is recorded on the project, and only the operator gives it.
- While it stands, it counts as the operator's yes for each `feature` task and note in that project:
  the `feature-note` row then answers `orch` for them, in the triage, the draft offers and the release alike.
- It opens the row for no entry outside the project.

A project with no goal works as today.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - changed-check-not-recorded-in-project-record (class scope, severity MEDIUM, open in rounds 1)
  - done-project-lifts-reached-budget (class design, severity MEDIUM, open in rounds 1)
  - goal-section-cut-at-fenced-heading-line (class design, severity MEDIUM, open in rounds 1)
  - last-run-retry-refused-by-own-count (class design, severity MEDIUM, open in rounds 1)
  - nested-goal-escapes-outer-budget (class design, severity MEDIUM, open in rounds 1)
  - replay-merges-approval-over-unseen-goal (class design, severity MEDIUM, open in rounds 1)
  - triage-prompt-forbids-feature-release (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
