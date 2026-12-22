## Goal

```markdown
Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes the machine side.

## Remove

- Tenter in `lym machine`: its install, check and setup steps in `internal/machinesetup` and `internal/machinecli`.
- The restore-bytes measurement, `internal/restorebytes`, with its command.
- The network document `docs/tenter-network.md` and its test package `internal/tenternetdoc`.
- The tent judge of the sandbox hubs in `internal/sandboxhub`.
- What only these parts use, in `internal/tenting` too.

## Rules

- Delete; build nothing in its place. Every other step of `lym machine` keeps its behaviour.
- A machine that already has tenter installed keeps it: lym neither uninstalls it nor warns about it.
- Before deleting a package, check that nothing outside tenting uses it; keep and name in the change description what something does use.
- Delete from `internal/tenting` only what this cut leaves unused. The rest goes later.
- Delete the tests, docs, PATTERN entries, contracts and stencil passages that describe the removed part. Add no test that something is gone.
- Research records under `docs/research` and `docs/benchmarks` stay as they are.
- The removed code stays readable at the tag `before-tenting-removal`.

## Done when

The tree builds, its gates pass, and no code or current doc names the removed parts.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-false-claims (class consistency, severity MEDIUM, open in rounds 1)
  - deny-body-rule-deleted-while-guard-ships (class design, severity MEDIUM, open in rounds 1)
  - errnotentroute-way-forward-dead-end (class design, severity MEDIUM, open in rounds 1)
  - test-executable-write-fix-unaccounted (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
