# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-07 08:47 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 18h · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Cut internal/loomcli tier1 test time to its 15 s target**<br>• loomcli tier1 still 25-29 s after the test-speed cuts | [`loomcli-tier1-speed`](design-loomcli-tier1-speed.md) | darn · solid | landing · Finalize | neve | `B [2]` | 32m<br>32m | loom, testkit |
| T3 | **Cut internal/gatecli tier1 and tier2 test time to their targets**<br>• gatecli still 34-51 s against 20 and 30 s targets; no remote farm | [`gatecli-speed-rest`](design-gatecli-speed-rest.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 32m<br>32m | gate, farm, testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Re-measure internal/loomcli tier1 on a quiet machine** | [`loomcli-tier1-sp-followup-4f9a06`](design-loomcli-tier1-sp-followup-4f9a06.md) |  | 3m<br>3m | loom, testkit |
