# P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board

Rendered 2026-12-02 12:21 UTC; every age below is as of then.
Under: [Board](README.md).

`claude-accounts` · Age 2h · Owner `neve`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (8)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **A machine-wide Claude account registry, lym claude login and run, and one desktop launcher per registered account** | [`account-registry`](design-account-registry.md)<br>[Sketch](decision-account-registry.md) | darn · solid |  |  |  | 0m<br>0m | claude, cwd, shuttle, desktop |
| T20 | `draft` **A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account** | [`account-letters`](design-account-letters.md)<br>[Sketch](decision-account-letters.md) | darn · light | T3<br>T12 |  |  | 0m<br>0m | claude, config, dobby, board, batten, shuttle, heddle |
| T22 | `draft` **beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses** | [`account-task-account`](design-account-task-account.md)<br>[Sketch](decision-account-task-account.md) | darn · light | T20 |  |  | 0m<br>0m | dobby, cwd, board, claude, batten, config, pattern |
| T23 | `draft` **Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log** | [`account-usage-ledger`](design-account-usage-ledger.md)<br>[Sketch](decision-account-usage-ledger.md) | darn · light | T22 |  |  | 0m<br>0m | claude, cwd, shuttle, pattern |
| T26 | `draft` **The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show** | [`account-forecast`](design-account-forecast.md)<br>[Sketch](decision-account-forecast.md) | darn · light | T23 |  |  | 0m<br>0m | claude, batten, orch, board, cwd, shuttle |
| T30 | `draft` **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) | darn · light | T26 |  |  | 0m<br>0m | claude, shuttle, dobby, batten, docs |
| T31 | `draft` **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T30<br>T7 |  |  | 0m<br>0m | orch, claude, shuttle |
| T32 | `draft` **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31<br>T7 |  |  | 0m<br>0m | reconcile, dobby, board |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T15 | **Claude accounts: lettered hub accounts over numbered machine accounts, forecast pacing, orch and task accounts inherited, shown on the board**<br>• `beam: autonomy false` | [`claude-accounts-design`](design-claude-accounts-design.md)<br>[Sketch](decision-claude-accounts-design.md) |  | 1d<br>14m | claude, config, board, orch, desktop |
