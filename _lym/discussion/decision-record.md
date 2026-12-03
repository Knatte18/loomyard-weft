## Goal

```markdown
## Seen (2026-12-03)

`account-pick-admission` landed with two departures from its decision D10, both accepted unconverged at its Code-Review:

- Dobby records an account reservation with an empty kind and model (review F2/F3).
  D10 asks for the run's first row's kind and model, but no code reads them before the run starts.
- `recordLaunch` (`internal/shuttleengine/claudeengine/sessionledger.go`) removes the reservation at the launch's first status line call that carries activity,
  where D10 and its tier1 criterion say the first status line call.
  The orch ruled the code right: `activeLaunches` counts only launches with a non-zero `LastActivity`,
  so removing the reservation earlier would drop the session from the burn until its first activity.

## Idea

- Amend D10's sentence "so that launch's first status line call finds and removes the reservation", and the matching tier1 criterion,
  to say the first status line call that carries the launch's activity.
- For the kind and model: add a reader that resolves a recipe's first row's kind and model before launch, and have dobby's reservation carry them;
  or amend D10 so a reservation without them is the design and the admission rates by the account's own measurements.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ahead-check-launches-first-session (class design, severity MEDIUM, open in rounds 1)
  - reader-failure-refuses-task-start (class design, severity MEDIUM, open in rounds 1)
  - run-profile-and-run-settings-unread (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
