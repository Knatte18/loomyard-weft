## Goal

```markdown
A run of the profile `evaluation` is told to change no file and commit nothing, and nothing checks it.
The profile runs no Code-Review round, so a commit the evaluator makes would land unreviewed.
A run with `darn.dossier` on already halts in that case, through `DossierFileDeps.ChangedPaths` in internal/loomshed/dossierfile.go.
That row does not run for an evaluation, so the same halt needs a darn setting of its own and a check on a row an evaluation runs.
It was left out of the task `goal-evaluation` because its entry asks for an ordinary task with a shipped brief and names no such check.

The arbiter of run goal-evaluation left this work outside the run when it ruled finding F9 of round 1 at Code-Bouncer: Accept the gap: the shipped instruction to change no file and commit nothing is the only guard in this task, and the evaluation profile stays as it is.

`goal-evaluation` must land first: it makes the profile `evaluation`, which the main branch does not have yet.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - evaluation-profile-inherits-hub-report-dir (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
