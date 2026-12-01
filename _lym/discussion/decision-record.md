## Goal

```markdown
The reed watchdog's name repair reads each live strand's whole transcript every 10 to 60 s (`internal/shuttleengine/claudeengine/sessionname.go`).
With a 194 MB orch transcript it read 1.2 to 1.8 GB per ten minutes, at up to 141 % of a CPU in bursts.

Fix idea: keep the offset and latest name per session and read only what was appended, or skip a transcript whose size and time are unchanged.

Evidence: `docs/research/hub-services-cpu-profile.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - scan-reset-checks-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
