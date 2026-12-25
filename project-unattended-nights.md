# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-25 17:12 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Start the farm on Windows only when the operator starts it**<br>• The Windows setup script registers a logon task and a tailnet feed that both start WSL, and with it the farm, unasked | [`farm-explicit-start`](design-farm-explicit-start.md) | darn | Code-Burler-Review | neve | `A [1]` | 56m<br>51m | farm |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Give a farm machine a gaming mode with its own list of programs**<br>• While a listed program runs, the farm on that machine keeps to chosen CPUs and fewer run slots | [`farm-gaming-mode`](design-farm-gaming-mode.md) | darn | T1 |  |  | 0m<br>0m | farm |
