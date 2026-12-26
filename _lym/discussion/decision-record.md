## Goal

```markdown
Operator decision (2026-12-26): a project driven by a goal is marked clearly as one, and what its goal is shows just as clearly.

## What was seen

The project `snake` in the sandbox hub `lyt` has an approved goal and works by itself towards it.

- The board's front page and the project's own page head it `P1 Snake · BEAM · self-driven`.
  Any beam with an orch of its own reads the same, so nothing says that a goal drives it.
- The front page shows only the project's brief, never the goal.
- The project's page holds the goal only as a part of the body, below the settings line and the brief.
  It does not say which checks have passed, or what is used of the budget.
- `lym board list --text` reads `self-driven` as for any other beam.

## What to build

Every place that shows a project to the operator tells a goal project from others:
the rendered front page, the project's page, `lym board list --text` and the hub view.

- **The mark:** the project's heading or line carries a mark of its own for a goal project.
  It says in plain words where the goal stands: not approved yet, working towards it, reached, or stopped, and then by what.
- **The goal:** the text under the body's `## Goal` stands right below the project's heading on the front page,
  on the project's page and in the hub view, under a label that says it is the goal.
  The project's page does not show it a second time further down.
  The one-line list shows the mark alone.
- **How far it has come:** the project's page and the hub view show how many of the must checks and should checks have passed,
  each check with its latest answer, and the hours, runs and evaluations used out of the budget.
  Before the first evaluation they say that no check has been tried yet.
  The front page shows the counts on one line.

All of it comes from what `lym board goal <slug>` reads already; store no new field.
A goal form that cannot be read shows the mark and what is wrong with the form, and never stops the board from rendering.
A project with no goal shows as it does today.

A rendered page shows the hours used as of its render time, which the page already states.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - goal-mark-ignores-budget-above (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
