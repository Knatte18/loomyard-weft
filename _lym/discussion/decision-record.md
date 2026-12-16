## Goal

```markdown
With `shuttle.tenting` on, `lym beam start` in the prime after `lym beam stop --all` brings the dobby up but refuses the orch: a prime start under tenter is refused because the orch's git dir is the code store's common dir, and lym starts the orch under tenter while the switch is on. A hub with tenting on loses its orch at every restart.

Idea: start the orch unconfined, as the closed-area design runs it, or grant the prime's common git dir so a tented prime start passes; pin it with a test that restarts a tenting hub.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - no-test-restarts-tenting-hub-orch (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
