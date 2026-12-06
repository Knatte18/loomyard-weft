# Lift the fallback cap once an account's five-hour reading has reset

An account with no measured rate is held to `claude.pacing.fallback_cap` sessions, 2 by default.
A hub on one account ran two runs and a third did not start.
Its five-hour reading was taken before the window's reset, so it was stale, and no rate was measured on it.
The seven-day window had been read fresh at 27 %, yet the cap held the third run until a running session ended.

The cap now holds only while the account's five-hour window holds a live reading, its reset still ahead.
Once that reset has passed since the reading, the account admits by the forecast and the seven-day limit alone.
The forecast already reads such a window as 0 % used with its whole length left, so the cap guards nothing there.
An account with no five-hour reading at all keeps the cap.

Closes #403

## Design decisions

- `accountForecast.fiveHourResetSinceRead` in `internal/shuttleengine/claudeengine/forecast.go` reports a five-hour reading whose `ResetsAt` is not after now.
  `refusalUntil` skips the fallback-cap refusal when it holds.
- The seven-day check, the five-hour target and the block check are unchanged and still apply to such an account.
- Taking a usage reading before admitting a session is not part of this change.
  It needs a new call to Claude's usage endpoint with the account's login, a new external boundary that this fix does not need.
- The reference doc `docs/reference/claude-accounts.md`, the package doc, the `fallback_cap` comment in `pacing.go` and `template.yaml` now state the lift.

## Tests

`TestAccountForecast_Refusal` gains two rows:
an account with no reading and no rate still refuses a third session,
and an account with a five-hour reading 8 hours past its reset and a fresh seven-day reading admits with 4 sessions active, forecasting 0 % and 27 %.

## To check by hand

- An account whose plan reports no five-hour window keeps the cap, since it holds no five-hour reading to reset.
  Check that this is the wanted result.
- The lift rule itself, a five-hour reading past its reset lifting the cap while a missing one keeps it, is a decision to confirm.
- Check that no other reference text still states the fallback cap as unconditional;
  the docs named above were updated.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
