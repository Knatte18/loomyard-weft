## Goal

```markdown
The shipped agent policy sets the proxy budget `session_bytes: 16384`.
During run cs-quantity-isnegative on `cs`, tenter reported six `session_bytes` overruns of about 16.7k between 21:09 and 21:10 UTC on 2026-12-18.
The run kept going.
A fix sets the budget from what a tented session sends in a normal run, or names why the overrun is expected and harmless.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Budget change rides on a tenter v0.13.2 fixture

Decision: Raise session_bytes to 1048576 in internal/tenting/agentpolicy/grants.yaml and bump go.mod to tenter v0.13.2, which the orch asked ten:orch to cut with the same fixture change; record the measured basis in the policy comment and docs/tenter-network.md. Until the tag exists, write the change and docs and wait on the tag for the gate.

Rationale: Option (a): the pin test stays honest, T5 lands before T6 which depends on it, and T6's later bump takes tenter main, which carries the same figure.

### Added after Discussion (parent, 2026-12-19): Bump to the next tenter release, not v0.13.2

Decision: Supersedes 'Budget change rides on a tenter v0.13.2 fixture': tenter has released v0.14.0 and v0.15.0, so the run bumps go.mod to the release ten:orch cuts with the lym-agent fixture's session_bytes at 1048576 (asked as v0.15.1), not to v0.13.2.

Rationale: ten:orch moved past v0.13 without the fixture change; a v0.13.2 tag on an old branch would leave loomyard behind tenter's current releases.

### Added after Discussion (parent, 2026-12-19): Budget folds into tent-policy-agent-cache; this run lands docs only

Decision: Option (b): drop this run's go.mod bump and grants.yaml and test edits, and land only the docs (the tenter-network.md basis and the trial report preamble). tent-policy-agent-cache bumps to tenter v0.16.0, whose lym-agent fixture already carries session_bytes 1048576, as part of its D1 copy.

Rationale: v0.16.0 carries all of tent-policy-agent-cache's fixture changes, so copying it here is that task's half-done D1 and breaks every tented start without its cache code; cutting a v0.13.2 was already dropped, and the budget reaches main in the same landing that copies the fixture.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - tenter-network-bullet-overstated-and-untraced (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
