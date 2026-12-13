## Goal

```markdown
A run that writes a sandbox hub only through the sandbox permit may still write that hub's creel.yaml. That includes creel.sandbox_hubs and creel.trusted_hubs, so an owner run can list its own hub there and gain, through the sandbox's runs, the hub-wide config and task-creation writes it is refused on its own hub. The ruling on F4 accepted this gap for the run. Closing it means passing the module name into configcli's hub-write guard from configDirs.refuseHubWrite's callers, and refusing the creel module when the write passes only through the sandbox permit.

The arbiter of run sandbox-hub-writes-from-runs left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Option (a): accept that an owner run can list its own hub in a sandbox's creel.sandbox_hubs and so reach its own hub through the sandbox's runs; the permit guards a mistaken write, not a determined agent, as the sandboxhub package doc states.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stencils-sandbox-grant-lacks-creel-exception (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
