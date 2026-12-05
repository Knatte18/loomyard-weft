# P0 Root: entries under no project

Rendered 2026-12-05 11:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Try Landlock in small standalone binaries before more area code goes into lym** | [`landlock-trial-binaries`](design-landlock-trial-binaries.md) | darn · research | Darn-Write | neve | `B [2]` | 49m<br>20m | process, tools |
| T4 | **Farm: the shared build store gatecli-farm-shared-toolchain left unbuilt** | [`farm-shared-build-store`](design-farm-shared-build-store.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 40m<br>39m | farm, gate |
| T5 | **Full autonomy stops too often: concrete rules for what full settles** | [`full-autonomy-real-rules`](design-full-autonomy-real-rules.md) | motif | Discussion-Burler-Fix | neve | `B [2]` | 27m<br>20m | arbiter, loom, orch, heddle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An old-layout hub gets a wrong way forward, and clone --reset refuses rewritten tags** | [`old-layout-hub-way-forward`](design-old-layout-hub-way-forward.md) | darn · solid |  | 1 |  | 45m<br>44m | config, fabric |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Farm: budget re-runs without a lease, and slot changes on a running server** | [`budget-finding-farm-draining`](design-budget-finding-farm-draining.md) | darn · solid | T4 |  |  | 25m<br>0m | farm, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **The parent lock grants a later waiter before the first one** | [`parent-lock-grant-order`](design-parent-lock-grant-order.md) | darn · solid |  |  |  | 40m<br>40m | batten, landing |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1d | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 41m<br>41m | farm, gate, testkit, dotnet |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 23h<br>22h | farm, gate |
