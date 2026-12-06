# P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call

Rendered 2026-12-06 14:53 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 47m · Owner `neve`

Built from `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. The operator wants every package's tests fast (operator, 2026-12-05): fabricengine went from about 2 min to under 20 s, and the other slow packages follow.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fast tests for internal/loomcli** | [`ts-loomcli`](design-ts-loomcli.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 47m<br>47m | loom |
| T10 | **Fast tests for internal/battencli** | [`ts-battencli`](design-ts-battencli.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 47m<br>47m | batten |
| T11 | **Fast tests for internal/beamcli** | [`ts-beamcli`](design-ts-beamcli.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 47m<br>26m | dobby, cli |
| T12 | **Fast tests for internal/boardengine** | [`ts-boardengine`](design-ts-boardengine.md) | darn · light | Darn-Write | neve | `B [2]` | 47m<br>26m | board |
| T13 | **Fast tests for internal/reedengine and internal/reedcli** | [`ts-reed`](design-ts-reed.md) | darn · solid | Darn-Write | neve | `B [2]` | 46m<br>26m | reed |
| T14 | **Fast tests for internal/hubreconcile** | [`ts-hubreconcile`](design-ts-hubreconcile.md) | darn · light | starting · Worktree-Create | neve |  | 46m<br>26m | reconcile |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Fast tier0 tests for internal/configsync** | [`ts-configsync`](design-ts-configsync.md) | darn · light |  | 1 |  | 46m<br>26m | config |
| T16 | **Split the long single scenario tests of pairteardown and boardcli** | [`ts-scenario-splits`](design-ts-scenario-splits.md) | darn · light |  | 2 |  | 46m<br>26m | cleanup, board |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet** | [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md) | darn · solid | T5 |  |  | 46m<br>26m | gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T17 |  |  | 47m<br>26m | gate, farm |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **Fast tests for internal/fabriccli** | [`ts-fabriccli`](design-ts-fabriccli.md) |  | 47m<br>47m | fabric |
