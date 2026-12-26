# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-26 16:08 UTC; every age below is as of then.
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

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | T1 |  |  | 22h<br>52m | dobby, farm |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script, the thread count and gaming mode into use**<br>• A deploy, one run of the new Windows script, the Process Lasso rule removed, 24 threads chosen in the farm window, and any games that need more room listed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 21h<br>14m | farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) |  | 3h<br>44m | farm, gate |
