# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-07 08:58 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 18h · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Cut internal/gatecli tier1 and tier2 test time to their targets**<br>• gatecli still 34-51 s against 20 and 30 s targets; no remote farm | [`gatecli-speed-rest`](design-gatecli-speed-rest.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 43m<br>43m | gate, farm, testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Re-measure internal/loomcli tier1 on a quiet machine** | [`loomcli-tier1-sp-followup-4f9a06`](design-loomcli-tier1-sp-followup-4f9a06.md) |  | 14m<br>14m | loom, testkit |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Cut internal/loomcli tier1 test time to its 15 s target**<br>• loomcli tier1 still 25-29 s after the test-speed cuts | [`loomcli-tier1-speed`](design-loomcli-tier1-speed.md) |  | 43m<br>43m | loom, testkit |
