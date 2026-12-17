## Goal

```markdown
## Seen

Found in docs/research/area-trial-sandboxes-round-3.md:
cs-quantity-iszero stood for about 17 minutes of awake time after its commit, 10 of them in the gate's own failing build.
Its gate fixer, opened at 20:30:59, ran its own gate call until the hibernation at 20:34:20
and stopped on an expired login 2 minutes after the wake.
That a draft in its input box had a revive refused is the orch's account; the session does not show it.
The sb-closed-reach writer waited on a question its orch held back for the operator's choice on the test tier,
and by the orch's account a revive skipped it.
`lym tender revive` skips a pane holding a draft, and a session not stalled on an API error, by design.

## Idea

Keep revive's guard as it is, and make its skip visible:
when revive skips such a session, its output names why and the way out,
and it tells the run's parent through creel, so a stop no one can see does not stand.
Revive types nothing new into the pane.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - operator-waiting-session-handed-to-orch (class design, severity MEDIUM, open in rounds 1)
  - stopped-notice-skips-held-beam-orch (class design, severity MEDIUM, open in rounds 1)
  - wrong-way-out-for-refused-sends (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
