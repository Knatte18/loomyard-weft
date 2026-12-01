## Goal

```markdown
`batten overview` used 10 to 12 % of a CPU under both measured loads.
Each poll (1 to 8 s) lists and judges every run as the dobby does, then judges each run again for what it owes.
That listing also settles code tips and starts pushers, so a display pane acts on runs, and `lym beam status` says it starts nothing while building the same view.

Fix idea: draw from what the dobby already read and recorded, and read without acting.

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
  - listing-record-not-tied-to-live-dobby (class design, severity MEDIUM, open in rounds 1)
  - read-only-path-acts-on-no-run-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
