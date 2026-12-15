# Size the orch reserve by the orchs' forecast need to the seven-day reset

An account the hub's orchs run on was kept from task sessions past a fixed `claude.pacing.orch_reserve` of its seven-day window, 85 % by default.
Close to the weekly reset that holds back far more room than the orchs can still use:
an account at 87 % with about 21 hours to its reset sat with only the orch on it, while every task session went to the other account.

The reserve now follows the orchs' measured use.
An orch account is held from a task session past its *orch limit*:
100 less the seven-day room the orch sessions on it are forecast to use until the window's reset,
never under `claude.pacing.orch_reserve`.
As the reset nears, the room shrinks and task sessions may take the account further.
With no orch rate measured, the key alone decides, as before.
A held account is still taken when no other logged-in account admits the session.

## How the orchs' need is forecast

- `orchWeekRate` (`internal/shuttleengine/claudeengine/forecast.go`) reads the account's sample log,
  keeping only the samples of the seven-day period that the latest one lies in.
  Each pair of consecutive samples gives the orchs their share of the seven-day rise:
  the rise over the launches active at the later sample, once per orch among them, as the existing per-key rates share it.
  The rate is that summed share over the wall time from the period's first sample to now, so hours no orch ran count as hours they used nothing.
- A seven-day window that never rose while the orchs ran counts one point, the tick it lacks, so a quiet log bounds the rate and does not zero it.
- The orchs need `claude.pacing.minimum_active_time` of summed active time in the log for the rate to count.
- `accountForecast.orchReserveLimit` turns the rate into the limit: `max(orch_reserve, 100 − rate × hours to the reset)`.
  `orderCandidates` stores it on each candidate, and `holdOrchReserve` compares the week's use with it in place of the key.
- `lym claude account show` names the limit on each orch account and, when a rate is measured, the rate and the key it is held above.
  The refusal a held account carries names the limit.

For example, with orchs measured at 0.1 seven-day points an hour and 20 hours to the reset, the limit is 98 %;
with 160 hours to go it is the key's 85 %.

## Design decisions

- **The key is a floor, not the rule.** `claude.pacing.orch_reserve` keeps its unit, range and default and is still the largest reserve:
  a written value bounds the reserve the same way it did, and only loosens near the reset.
  No written value needs rewriting, so no config reinterpretation ships.
  The key is a machine key besides, set in the machine layer, which a reinterpretation never touches.
- **The whole sample log, not `claude.pacing.rate_span`.** The seven-day percentage ticks far more slowly than the five-hour one.
  Over the one-hour rate span an orch rarely sees a tick, and the one-point bound would then put the need above the key's room most of the week.
  The log is kept a day, which gives the weekly rate enough ticks.
- **Wall time, not active time.** An orch idles most of the time.
  A rate per active hour times the hours to the reset would count every hour as busy and keep the reserve near the key.
- **Every orch session on the account counts.** Accounts are machine-wide and a sample names a launch's role, not its hub,
  so the forecast counts the orchs of every hub on the account.
  That can only enlarge the reserve.

## Tests

`TestHoldOrchReserve` (`internal/shuttleengine/claudeengine/pickorder_test.go`) is a table test, one row per case:
no orch rate, where the key holds;
a near reset, where the orchs need less room than the key leaves;
use past the forecast room, which is held;
a far reset, where the key is the least limit;
a window that never rose, which counts one point;
orchs active under the minimum, which give no rate;
and an earlier week's samples, which add no wall time.
The existing reserve tests in `accountreserve_test.go` and `accountverbs_test.go` measure no orch rate and keep their key-only expectations.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
