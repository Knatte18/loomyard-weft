# P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board

Rendered 2026-12-03 07:56 UTC; every age below is as of then.
Under: [Board](README.md).

`claude-accounts` · Age 22h · Owner `neve`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Account admission guards the five-hour window only, close to its limit** | [`pacing-five-hour-only`](design-pacing-five-hour-only.md) | darn · solid | starting · Worktree-Create | neve |  | 3m<br>3m | claude, dobby, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T6 |  |  | 19h<br>41m | orch, claude, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31 |  |  | 19h<br>19h | reconcile, dobby, board |
