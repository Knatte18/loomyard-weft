## Goal

```markdown
## Seen (2026-12-03)

`account-pick-admission`'s board body carried an operator decision (2026-12-02):
a later launch in a run that no account admits is not started, but waits for account room, shown in the overview.
The run's decision record did not carry it (D9 and D10's Bound say the opposite), and the change does not build it:
only dobby's run start is held, and a later fresh auto launch inside a run goes ahead on the order's fallback account.

## Idea

Hold a fresh auto launch inside a run while no account admits it, as dobby holds a run start,
and show that wait in the account overview beside dobby's "waits on account room".
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - fresh-fallback-and-retries-skip-room-wait (class design, severity MEDIUM, open in rounds 1)
  - operator-agent-session-waits-for-room (class design, severity MEDIUM, open in rounds 1)
  - pause-begun-during-room-wait-not-honoured (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
