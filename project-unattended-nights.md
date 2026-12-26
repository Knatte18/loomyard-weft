# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-26 13:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

## Aim

Neve and Septim run full auto whenever the operator is away, and a fault in the farm, the network or an agent costs no run and no wait for the operator.

## Operator decision (2026-12-25)

The next days have much spare capacity, and hardening goes first:

1. the farm and gate faults, and the stops that name no cause, among the GitHub issues 538 to 554 are fixed;
2. `run-fault-trial` then breaks runs on purpose in a sandbox hub, and what does not recover by itself becomes new tasks here.

`septim-six-gates` found that Septim holds three whole gates at once with all files in RAM, not six.
`farm-disk-storage` puts the files on disk, and `farm-disk-measure` then measures again and settles how many fit.

## Operator decision (2026-12-26)

The project ends with a real night without the operator, once the fixes and `run-fault-trial` are done.
Afterwards the orch goes through what stopped, what was settled and what waited, and each failure becomes a task here.
The project is finished when such a night costs no run and leaves nothing waiting on the operator that lym could have settled.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Let the farm keep a hub's files on disk, by default**<br>• Disk by default, RAM for the hub that asks; one day unused and it goes | [`farm-disk-storage`](design-farm-disk-storage.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 48m<br>48m | farm, gate |
| T5 | **Tackler cannot judge a stop at a detached chain commit**<br>• The Finalize halt from files a batch gate rewrote is fixed by 54a7eba4d; the tackler still refuses a stop whose HEAD is detached | [`tackler-detached-chain-head`](design-tackler-detached-chain-head.md) | darn · light | starting · Worktree-Create | neve |  | 5m<br>1m | landing, shed |
| T7 | **A task session cannot add or remove a throwaway worktree in the sandbox hub**<br>• A task session cannot add or remove a throwaway worktree in a sandbox hub, and entries do not learn of the limit | [`sandbox-worktree-from-task`](design-sandbox-worktree-from-task.md) | darn · light | starting · Worktree-Create | neve |  | 5m<br>1m | fabric, board |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **quarry move refuses a destination under .scratch**<br>• lym quarry move refuses a destination under the .scratch link, so a dropped span goes through a throwaway file in a package | [`quarry-move-scratch-destination`](design-quarry-move-scratch-destination.md) | darn · light |  | 1 |  | 6m<br>1m | quarry |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Gate halts: wait out a farm with no verdict, and give a budget halt a whole, single reason**<br>• A run halts for a human when the farm can give no verdict, instead of waiting for the farm and re-running the gate | [`farm-no-verdict-wait`](design-farm-no-verdict-wait.md) | darn · solid | T1 |  |  | 6m<br>1m | gate, loom, darn, farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate calls: announce the fixer commit, report send figures, and treat a vet crash as no verdict**<br>• The cold fixer of gate test commits on the caller branch, which neither the spawn prompt nor the gate help says | [`gate-fixer-commit-unannounced`](design-gate-fixer-commit-unannounced.md) | darn · solid | T1<br>T2 |  |  | 6m<br>1m | gate, farm, stencil |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Gate refuses a run session's tier 3 call that names one test**<br>• Let a run session make a tier 3 call whose filter names exactly one fully qualified test | [`run-one-named-tier3-test`](design-run-one-named-tier3-test.md) | darn · solid | T1<br>T2<br>T4 |  |  | 5m<br>0m | gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver |  |  |  | 19h<br>1h | dobby, farm |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, the Process Lasso rule removed, and checks of what never ran on Windows | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 19h<br>3h | farm |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) | T1 |  | 48m<br>45m | farm, gate |
