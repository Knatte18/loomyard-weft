# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-06 15:24 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 1h · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fast tests for internal/loomcli** | [`ts-loomcli`](design-ts-loomcli.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | loom |
| T13 | **Fast tests for internal/reedengine and internal/reedcli** | [`ts-reed`](design-ts-reed.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>57m | reed |
| T14 | **Fast tests for internal/hubreconcile** | [`ts-hubreconcile`](design-ts-hubreconcile.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 1h<br>57m | reconcile |
| T15 | **Fast tier0 tests for internal/configsync** | [`ts-configsync`](design-ts-configsync.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>57m | config |
| T16 | **Split the long single scenario tests of pairteardown and boardcli** | [`ts-scenario-splits`](design-ts-scenario-splits.md) | darn · light | Darn-Write | neve | `B [2]` | 1h<br>57m | cleanup, board |
| T17 | **Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet** | [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>57m | gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T17<br>T2 |  |  | 1h<br>3m | gate, farm |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure the test-speed gains again, before and after side by side**<br>• Paired before/after gate calls per P3 package with load recorded, to decide follow-ups | [`ts-remeasure`](design-ts-remeasure.md) | darn · research | T7<br>T8<br>T13<br>T14<br>T15<br>T16<br>T17 |  |  | 1m<br>1m | gate, testkit |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **Fast tests for internal/boardengine** | [`ts-boardengine`](design-ts-boardengine.md) |  | 1h<br>57m | board |
