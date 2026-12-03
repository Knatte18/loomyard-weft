# Hold only the five-hour forecast to a target, set close to its limit

With `beam.account: auto`, dobby held every released task with `waiting for account room on A [1] (7d 146.4%)`,
though A had used 22 % of its seven-day window.
Admission in `internal/shuttleengine/claudeengine/forecast.go` held every window an account reports to one `claude.pacing.target`, 85 %,
and counted each window's burn up to `claude.pacing.horizon`, five hours.
The weekly window therefore refused a session whenever five hours at the present burn passed the target,
which held back a day the operator wants to run at full speed.

## What changes

- Only the five-hour window's forecast is held to a target.
  A session is refused when the five-hour forecast with it passes the new `claude.pacing.five_hour_target`, 95 % by default,
  so an account runs as near its five-hour limit as it can without reaching it.
  A usage limit's block and the fallback cap refuse as before.
- The seven-day forecast refuses no session.
  A seven-day window already at its limit does still refuse, until its reset.
  In the pick order, an account refusing for that reason ranks after the other refusing accounts, whatever its weighted total.
  The week otherwise weighs only through `claude.pacing.weights.weekly_spend`.
- The burn measurement no longer overcounts a quiet key.
  The burn reported on account A was over 20 points an hour, where A had used 22 % in about 19 hours.
  The overcount fixed here was not compared against that account's usage, and may not explain all of it.
  Before, a key whose sessions saw no rise was rated at one point over its active time,
  and a kind's share of a rise was raised to one point, so shares summed past the account's real rise.
  Now a kind, or a kind and model, with no rise gives no rate, and the next key gives it;
  a smaller key's share counts as it is.
  A key active long enough whose sessions saw no rise caps the next key's rate at one point over its own active time.
  The account's own rate still counts a rise under one point as one.
- `claude.pacing.target` is retired and reads as absent.
  A machine file that still holds it gets a warning in the log, once per file per process, and a warning row in the account overview,
  both naming `lym config claude --layer machine --unset pacing.target` and the command that sets `pacing.five_hour_target`.
  `readMachineAccountKeys` became `readMachineRetiredKeys` to read the pacing key beside the retired account keys.
- `docs/reference/claude-accounts.md`, `docs/overview.md`, the `claudeengine` package doc and `template.yaml` describe the new rule.
  The `template.yaml` comment on `horizon` no longer says the seven-day window refuses within it.

## Design decisions

- The five-hour target is its own setting rather than a lowered `target`, so no window shares a threshold with another.
  The retired key is not mapped onto it: its value was chosen to hold every window, 85 % by default,
  and would pull the five-hour window away from its limit.
- The seven-day forecast refuses nothing, yet a full week still refuses:
  an account with no week left has no room, and admitting onto it would only run into the usage limit.
- A window the account's plan lacks never refuses.

## To check by hand

- No run against live accounts was made, and the reported burn on account A was not compared with its real usage.
  Check on a machine with `beam.account: auto` that a day with a low weekly use now admits released tasks,
  and that the measured five-hour burn on an account reads near its real rise.
- `forecast.go`, `accountreserve.go`: a seven-day window at its limit refuses admission, and with it a reservation.
  Check that this is the intended reach of the refusal, and that an account whose reset has passed reads fresh and admits.

## Merge danger

**Door:** one-way
**Blast radius:** claudeengine
