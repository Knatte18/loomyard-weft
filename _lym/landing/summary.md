# claudeengine: order the auto account pick by a measured-rate forecast

The auto pick of a Claude account used to take the account whose quota would go unused first.
It now takes the account a forecast ranks first, built from the rates the machine's own sessions were measured at,
and the overview, `lym beam status` and `lym claude account show` show that forecast per account.

## What changes

- **Forecast** (`claudeengine/forecast.go`).
  From two consecutive samples of one account in one window period that both hold an active launch,
  the rise in used percentage is shared equally among the launches active at the later sample.
  A key's rate is its summed share of the rise over `rate_span` divided by its launches' summed active time, in points an hour per launch.
  The rate is never below one point divided by that active time, so a span in which the percentage did not tick bounds the rate rather than zeroing it.
  Keys run by kind and model, then kind, then the whole account; the first whose active time reaches `minimum_active_time` gives the rate.
  An account's burn is the sum of the rates of its active launches and open reservations.
  A window's forecast is its used percentage plus the burn times the horizon, the hours to its reset capped at `horizon`.
  A window whose reset has passed reads fresh; a window an account with readings never reported is one its plan lacks and never binds.
- **Admission** (`claudeengine/accountadmit.go`).
  An account admits one more session of a kind and model when, in every window with a reading, the forecast with that session's rate added stays at or under `target`.
  An account none of whose keys reaches the minimum active time also admits only while its active launches and open reservations number fewer than `fallback_cap`.
  With pacing off every account admits.
- **Pick** (`claudeengine/pickorder.go`).
  One function scores each admitting account over named factors, `weekly_spend` and `window_room`, and orders by the weighted sum.
  `weekly_spend` counts weekly headroom the five-hour windows cannot reach before the weekly reset as lost.
  The pick works on numbered accounts, so two letters that map to one number are one quota, counted once.
  A window whose reset has passed counts as fresh, so the account is picked from the first launch after the reset.
  A new factor is one entry in that table.
- **Reservations and pick records** (`claudeengine/sessionledger.go`).
  The session ledger gains reservations, `{id, account, kind, model, written or renewed time}` with a 10 minute lapse, which count in the burn.
  It also gains one record per pick: time, kind and model, and for each candidate its number, every factor's input and score, its total and whether it admitted; the chosen one is marked.
  Both are pruned with the ledger's samples.
  The first stamp that carries activity drops the launch's reservation.
- **Config** (`claudeengine/pacing.go`, `config.go`, `template.yaml`).
  `claude.pacing` holds `enabled`, `target` (85), `rate_span` (1h), `minimum_active_time` (15m), `fallback_cap` (2), `horizon` (5h) and `weights`.
  Each is a Machine key classified in `ConfigSpec`, read at every pick and admission, so `lym config` tunes it with no deploy.
  Config load refuses a `rate_span` longer than the samples are kept, a target of 0 or less or over 100, a fallback cap below 1,
  a duration that does not parse, and a weight naming no factor; each refusal names the key and its way forward.
- **Views.**
  `lym batten overview` and `lym beam status` gain an account block (`battencli/overviewaccounts.go`, `beamcli`, `boardengine/beammodes.go`).
  It shows each registered account by its letters and number,
  and each window with use, reset, reading age and forecast, an absent window named, a stale reading marked and a usage-limit block named.
  `lym claude account show` names accounts by letter and number, and adds the forecast, the active launches per kind and open reservations.
  `lym claude account show --explain` prints the latest picks from the ledger, newest first, each candidate with its factor scores.
- **Capability.**
  `shuttleengine.AccountKeeper` gains `AdmitAccount`, `AccountOrder` and `ExplainPicks`; `AccountOverview` carries forecasts.
  Callers outside `claudeengine` reach the forecast only through it.
- Docs (`docs/reference/claude-accounts.md`, `docs/overview.md`), the `account` comment in the dobby template and `hubgeom` read the new behaviour.

## Design decisions

- The horizon caps a window's forecast, so the seven-day window refuses only a burn that would pass the target within the next five hours, and the week is spent rather than hoarded.
- The pick's factors, weights and thresholds all live under `claude.pacing`, so tuning an iteration is a config change; only a new factor changes code.
- The tests pin these cases (`forecast_test.go`, `pickorder_test.go`, `config_test.go`, `overviewaccounts_test.go`):
  - An account at 50% with 4 hours to its five-hour reset and 8 points an hour per run admits a first run, forecast 82%, and refuses a second, forecast 114%.
  - A seven-day window at 50% resetting in 120 hours with 2 points an hour per run admits a first run (60%) and a second (70%), where a projection to its reset would forecast 290% and refuse.
  - Two launches of one key active together for an hour over a 16-point rise rate the key at 8 points an hour.
  - A key with 20 minutes of active time and no rise rates a session at 3 points an hour, not 0.
  - An account whose samples show no rise over less than the minimum active time admits two sessions and refuses a third.
  - A `rate_span` over the pruning age is refused at load, and the overview names an absent window and marks a stale reading.
- The equal share among active launches spreads a heavy row's burn over a light one in the same sample; the per-kind keys separate them only as samples accumulate.

## To check by hand

- Nothing in this change writes a reservation: the forecast reads them and a launch's first activity drops them, and the admission step that writes them lands separately.
  Until then only tests set `Reservations`, so the burn counts none in practice.
- Open `lym batten overview` on a window of a beam with no dobby, and on one with a dobby, and confirm the account block shows in both (`battencli/overview.go`, `frame`).
- Read the `SwitchAccount` doc (`claudeengine/accountswitch.go`) and the `pacing` comments of `claudeengine/template.yaml` against the new pick order.
- Run `lym claude account show`, `lym claude account show --explain`, the overview and `lym beam status` on a machine with two registered accounts and read the forecasts.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
