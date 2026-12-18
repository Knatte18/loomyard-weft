# P3 Neve and Septim run full auto overnight with no one watching

Rendered 2026-12-18 20:05 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid | halted · Code-Bouncer | neve | `A [1]` | 11h<br>48m | farm, deploy |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 32 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1d<br>1h | farm |
