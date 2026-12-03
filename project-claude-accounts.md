# P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board

Rendered 2026-12-03 07:33 UTC; every age below is as of then.
Under: [Board](README.md).

`claude-accounts` · Age 21h · Owner `neve`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T6 |  |  | 19h<br>19m | orch, claude, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31 |  |  | 19h<br>19h | reconcile, dobby, board |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T30 | **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) |  | 19h<br>12h | claude, shuttle, dobby, batten, docs |
