# The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show

`account-forecast` · Task · feature, claude, batten, orch, board, cwd, shuttle · starting · Worktree-Create

Decision record: [Sketch](decision-account-forecast.md)

Depends on: [`account-usage-ledger`](design-account-usage-ledger.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-usage-ledger's readings, ledger and samples
Delivers: D8 whole: rates per kind and model, kind and account over the rate span with the minimum active time, the burn, the forecast at the five-hour horizon, admission against the target, the fallback cap of 2, claude.pacing.enabled, target and rate_span as Machine keys with rate_span refused past the pruning age. It fixes the reservation record in the ledger, {id, account, kind, model, written or renewed time, lapse 10 minutes}, and counts open ones in the burn; account-pick-admission writes it. It also builds D9's candidate order and its removal of the expiring-quota pick: today's auto pick takes the forecast order. D15 whole: an account block in lym batten overview and lym beam status, each registered account with its letters and number, each window with use, reset, reading age and forecast, an absent window named, a stale reading marked, a block named; lym claude account show by letter and number with the forecast and active launches per kind; the README's per-account Settings rows read the machine-wide store
Exports: the capability's admit check for an account, kind and model, the candidate order and the account overview with forecasts, which account-pick-admission uses

The part changes these packages:

- internal/shuttleengine/claudeengine (about 950 changed lines)
- internal/battencli (about 200 changed lines)
- internal/beamcli (about 60 changed lines)
- internal/boardengine (about 120 changed lines)
- internal/hubgeom (about 40 changed lines)
- internal/claudecli (about 30 changed lines)
- internal/shuttleengine (about 40 changed lines)

## Operator decision (2026-12-02)

- One algorithm picks the account for a launch from the factors the operator wants, and its code is easy to change:
  one function or table in one place, with the factors as named inputs, so a new factor or weight is a small edit.
- The factors the operator steers by today:
  - Spend every account's weekly quota before its reset, the earliest weekly reset first.
  - Spread that spending over the week's five-hour windows, pacing each to end near 80-90%, never overloading one.
  - A quota left in the week that the five-hour windows cannot reach before the weekly reset counts as lost, not as headroom.
  - An account whose window has reset is picked from the first launch after the reset, never from a stale reading.
- The algorithm is the same on every machine; its inputs vary: the machine's numbered accounts and its Machine pacing keys.
- It works on numbered accounts, never on letters: two letters mapped to one number, such as A and B to account 1, are one quota, counted once.
- The record carries this as "Added after Discussion (operator, 2026-12-02): One easily changed pick algorithm over named factors".
- The algorithm is tuned over many iterations: every weight and threshold it reads is a Machine key under `claude.pacing`, changed with `lym config` and no deploy.
- Each pick records every candidate's factor inputs, scores and total in the session ledger, and `lym claude account show --explain` prints the latest picks.
  The record carries this as "Added after Discussion (operator, 2026-12-02): The pick is tuned from config and explains each choice".
