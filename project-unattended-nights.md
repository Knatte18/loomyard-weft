# P3 Neve and Septim run full auto whenever the operator is away, day or night

Rendered 2026-12-25 10:56 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Measure the gate times on Septim with its new CPU**<br>• Compare landing gates on the 9950X3D with the recorded ones on the 9800X3D, same trees | [`farm-new-cpu-gate-times`](design-farm-new-cpu-gate-times.md) | darn · research | landing · Finalize | neve | `B [2]` | 27m<br>27m | farm, gate |
