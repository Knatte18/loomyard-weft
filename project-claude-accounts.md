# P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board

Rendered 2026-12-02 09:41 UTC; every age below is as of then.
Under: [Board](README.md).

`claude-accounts` · Age 4m · Owner `neve`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B3 |  | **Account choice forecasts use and paces sessions to fill each window by its reset**<br>• Replace hard window thresholds with a forecast from measured use per session, pacing sessions so each five-hour window ends near 80-90% at its reset | [`account-threshold-spreads-load`](design-account-threshold-spreads-load.md) |  | 13h<br>4m | claude |
| B4 |  | **An orch session runs on the account lym picks for its prime or beam**<br>• Orch launches and relaunches export CLAUDE_CONFIG_DIR from beam.account, and a verb moves a running orch to another account | [`orch-follows-beam-account`](design-orch-follows-beam-account.md) |  | 2h<br>4m | claude, orch, batten |
| B8 |  | **A beam sets its orch's account and its tasks' account apart, both inherited**<br>• Two account settings per beam or project: its own orch session and the tasks under it, each inherited downward | [`task-account-not-inherited`](design-task-account-not-inherited.md) |  | 1h<br>4m | claude, config, batten |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Pick an auto account per fresh session, paced over its five-hour window** | [`account-five-hour-pacing`](design-account-five-hour-pacing.md) |  | 15h<br>4m | claude, dobby |
| E12 |  | **The board always shows the account a running task uses** | [`board-shows-picked-account`](design-board-shows-picked-account.md) |  | 15h<br>4m | board, claude |
| E14 |  | **lym runs only on named, numbered Claude accounts and logs each in with one verb**<br>• Drop the default login from lym, name accounts per hub and map names to machine account numbers, and add lym claude login | [`claude-accounts-named-no-default`](design-claude-accounts-named-no-default.md) |  | 2h<br>4m | claude, config, desktop |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) |  | 1d<br>4m | claude, batten |
