## Goal

```markdown
A whole run puts every word of `gate.tiers.<tier>.all_targets` into one invocation (`scopeInvocations` in `internal/gatecli/tiers.go`), and `dotnet test` takes one project.
The example tier in `docs/dotnet-hub.md` names two projects there, so by the code its whole run fails with MSB1008. This was read from the code, not run.
Explicit targets run one invocation per project since `dotnet-gate-several-projects`.

Splitting the whole run the same way also needs the green record to change: `recordPass` and `subtract` in `internal/gatecli/green.go` take a pass as whole only when one invocation ran every word of `all_targets`.
The other way is to refuse several projects there and name a solution file in the guide.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - all-targets-slash-switch-split (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
