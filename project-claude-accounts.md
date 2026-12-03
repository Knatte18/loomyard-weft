# P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board

Rendered 2026-12-03 06:56 UTC; every age below is as of then.
Under: [Board](README.md).

`claude-accounts` · Age 21h · Owner `neve`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) | darn · light | Code-Burler-Fix | neve | `A` | 18h<br>12h | claude, shuttle, dobby, batten, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T30 |  | `A` | 18h<br>18h | orch, claude, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31 |  | `A` | 18h<br>18h | reconcile, dobby, board |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **Every board view shows the account a running task uses**<br>• Always show the account number a running task runs on, with its current letter, as A [1] | [`board-account-always`](design-board-account-always.md) |  | 12h<br>10h | board, claude |
