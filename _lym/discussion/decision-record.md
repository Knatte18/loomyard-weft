## Goal

```markdown
## Seen (2026-12-03)

With `beam.account: auto`, dobby held every released task with `waiting for account room on A [1] (7d 146.4%)`:
A had used 22 % of its seven-day window, yet its forecast with one more session was over 130 %.
Admission (`internal/shuttleengine/claudeengine/forecast.go`) applies one `claude.pacing.target`, 85 % by default, to every window an account reports,
and counts each window's burn up to `claude.pacing.horizon`, five hours.
So the weekly window refuses a session whenever five hours at the present burn would pass the target,
which holds back a day the operator wants to run at full speed.
The measured burn also looks high: over 20 points an hour on A, where A used 22 % in about 19 hours.

## Operator decision (2026-12-03)

- The seven-day window does not hold a session back here and now.
  The hub does not run around the clock, and a day may run as much as it can with nothing the rest of the week, so the weekly forecast never refuses a session.
- The five-hour window is guarded: a session is refused when it would bring the account to its five-hour limit,
  and admission keeps the account as close to that limit as it can without reaching it.

## Work

- Admission checks the five-hour window only; the seven-day window stays out of admission (it may still weigh in the order).
- The five-hour target sits close to the limit, as its own setting.
- Check the burn measurement against the account's real usage and fix it if it overcounts,
  for example when the rise between two samples is shared out per session and then summed per active session.
- `docs/reference/claude-accounts.md` describes the new rule.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - exhausted-seven-day-window-admits (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
