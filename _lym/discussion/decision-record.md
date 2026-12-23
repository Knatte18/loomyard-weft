## Goal

```markdown
## What was seen

A project on a repository shared with colleagues ran with `beam.pull_request` at `trail`.
Every task landing in it opened a pull request, and GitHub mailed a colleague about 70 times.

A new beam sets no value of its own, so its tasks take the nearest value up the project chain to the prime,
and the shipped `review` where none is set.
Nobody chooses pull requests for the project, yet everyone watching the repository gets the mail.

## The change

- A new beam starts with `beam.pull_request: off` in its own `beam.yaml`, whatever its parent or the prime has set.
  The Beam-Up of `internal/pawlengine` is the natural place:
  before the first mark it already drops the account keys the pair's `beam.yaml` forked with.
- It is written once, at creation.
  A value the operator sets on the beam later stays, also when Beam-Up runs again.
- An existing beam keeps its setting.
- The shipped default in `internal/dobbyengine/template.yaml` and the prime's value stay as they are.

## What stays the same

- `off` still opens a pull request where GitHub's rules for the parent branch require one.
- `lym beam pr open` still opens the one pull request from the beam into its parent.
- The beam's landing carries the value to no parent, and its config-change notice does not name it.

State the new start value where the help of `lym beam create`, the docs and the orch role describe a new beam.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - beam-start-value-change-reach-undocumented (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
