## Goal

```markdown
## What was seen

A lym verb a tented agent calls starts a detached daemon when none answers:
creel's daemon, the board pusher, the run pusher, the farm listener and the farm start (`proc/proc_linux.go` `Setsid`).
Started inside a tent it lives in the tent's PID namespace and dies with the session,
and a farm listener there sits behind the tent's network, so the farm cannot reach it.

## Idea

A lym verb running inside a tent never starts a hub daemon itself:
it asks an unconfined lym process, such as the dobby, to start it, or fails with a way forward naming `lym beam start`.
lym knows it runs inside a tent from an environment variable tenter sets or lym's own launch sets.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - fabric-detached-push-starts-in-tent (class scope, severity MEDIUM, open in rounds 1)
  - farm-refusal-way-forward-starts-no-farm (class design, severity MEDIUM, open in rounds 1)
  - summary-blast-radius-too-narrow (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
