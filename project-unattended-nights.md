# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-25 11:14 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Measure the gate times on Septim at 32 threads**<br>• Same calls as the 16-thread round, added to its report | [`farm-32-threads-gate-times`](design-farm-32-threads-gate-times.md) | darn · research | landing · Finalize | neve | `A [1]` | 16m<br>16m | farm, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Run the pair of gates on Septim again and find what holds gatecli up**<br>• Three pairs at 32 threads after the file-watch limit was raised, and where internal/gatecli spends its 38 s | [`farm-pair-watch-limit`](design-farm-pair-watch-limit.md) | darn · research | T2 |  |  | 19m<br>0m | farm, gate |
