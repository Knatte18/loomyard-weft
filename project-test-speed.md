# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-06 18:27 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 4h · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 4h<br>3h | gate, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure the test-speed gains again, before and after side by side**<br>• Paired before/after gate calls per P3 package with load recorded, to decide follow-ups | [`ts-remeasure`](design-ts-remeasure.md) | darn · research | T7 |  |  | 3h<br>3h | gate, testkit |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Fast tests for the non-farm decisions of internal/gatecli**<br>• Second half of ts-gatecli: non-farm decisions to I/O-free tier0 rows, corrupt-token refusals back | [`ts-gatecli-nonfarm`](design-ts-gatecli-nonfarm.md) | darn · solid | T7 |  |  | 0m<br>0m | gate, testkit |
