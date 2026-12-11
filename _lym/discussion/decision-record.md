## Goal

```markdown
Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The task asked its writer to clone a sandbox hub, configure it and start one run there.
`lym fabric clone` is refused from a task session outside `.lym/harden-sandbox`; hub-wide config writes and task creation are refused to it too.
The writer stopped and the orch ran the three steps.

## Decision (operator, 2026-12-11)

Catch it when the task is filed:
a task write whose body asks the writer to clone a hub, write hub-wide config or create tasks on another hub
gets a warning naming those steps as the orch's or the operator's,
so the body moves them into the steps someone outside the run takes before it starts.
No trial profile gains the power to build a hub.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - steps-patterns-miss-common-wordings (class design, severity MEDIUM, open in rounds 1)
  - steps-warning-claims-asks-not-names (class design, severity MEDIUM, open in rounds 1)
  - steps-warning-silent-write-paths (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
