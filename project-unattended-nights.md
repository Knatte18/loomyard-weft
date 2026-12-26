# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-26 08:35 UTC; every age below is as of then.
Under: [Board](README.md).

[`unattended-nights`](design-unattended-nights.md) · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

## Aim

Neve and Septim run full auto whenever the operator is away, and a fault in the farm, the network or an agent costs no run and no wait for the operator.

## Operator decision (2026-12-25)

The next days have much spare capacity, and hardening goes first:

1. the farm and gate faults, and the stops that name no cause, among the GitHub issues 538 to 554 are fixed;
2. `run-fault-trial` then breaks runs on purpose in a sandbox hub, and what does not recover by itself becomes new tasks here.

`septim-six-gates` measures whether the farm can take more runs at once.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` `parked` **Break runs on purpose in lyt and see what recovers by itself**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | U1 |  |  | 14h<br>14h | dobby, farm |
| T5 | `draft` `parked` **Measure three and six whole gates at once on Septim**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | U1 |  |  | 14h<br>14h | farm, gate |
| T8 | `draft` **A farm held to fewer CPUs runs slowly and stops runs on false CPU cost findings**<br>• Gaming mode holds the farm in Windows alone; hold it in Linux too, and judge no CPU cost under a limit | [`farm-cpu-baseline-noise`](design-farm-cpu-baseline-noise.md) | darn · solid |  |  |  | 12h<br>11h | gate, farm |
| T9 | `draft` **A run halts at Land when another run is landing in the same seconds**<br>• The pull after a landing reads another run's commit that is not pushed yet as a diverged branch, and halts the run | [`land-pull-in-flight-landing`](design-land-pull-in-flight-landing.md) | darn · solid |  |  |  | 12h<br>12h | landing, fabric |
| T11 | `draft` **The batten tackler does not start when no trace directory resolves**<br>• Two empty log paths fail the tackler's prompt, so a stop it could have settled goes to the orch | [`tackler-empty-trace-markers`](design-tackler-empty-trace-markers.md) | darn · light |  |  |  | 12h<br>12h | batten, shed |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, and the Process Lasso rule removed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 14h<br>13h | farm |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **After a wake from hibernation the orchs get notices that ask for nothing**<br>• The push summary counts sleep as waiting time, and a handed-on question comes with a second mail that says the same | [`wake-notice-flood`](design-wake-notice-flood.md) |  | 0m<br>0m | dobby, orch |
