## Goal

```markdown
## Seen (2026-12-03)

`account-pick-admission`'s fixer, fixing finding F1 (a session resumed under auto names no run directory, and `Runner.start`'s orphan sweep can remove the recorded run directory before Prepare runs),
found the same resume-without-run-dir defect in `internal/orchcli/start.go` `resumeOrch`, outside that review's findings.

## Idea

Give the orch's resume the same fix F1 gets: resume names the run directory it reattaches to, and the orphan sweep keeps it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
