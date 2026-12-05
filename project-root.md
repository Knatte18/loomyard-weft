# P0 Root: entries under no project

Rendered 2026-12-05 10:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Try Landlock in small standalone binaries before more area code goes into lym** | [`landlock-trial-binaries`](design-landlock-trial-binaries.md) | darn · research | Darn-Write | neve | `B [2]` | 32m<br>4m | process, tools |
| T4 | **Farm: the shared build store gatecli-farm-shared-toolchain left unbuilt** | [`farm-shared-build-store`](design-farm-shared-build-store.md) | darn · solid | Darn-Write | neve | `B [2]` | 23m<br>22m | farm, gate |
| T5 | **Full autonomy stops too often: concrete rules for what full settles** | [`full-autonomy-real-rules`](design-full-autonomy-real-rules.md) | motif | Discussion-Write | neve | `B [2]` | 11m<br>3m | arbiter, loom, orch, heddle |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1d | shuttle |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **An old-layout hub gets a wrong way forward, and clone --reset refuses rewritten tags** | [`old-layout-hub-way-forward`](design-old-layout-hub-way-forward.md) |  | 29m<br>27m | config, fabric |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 24m<br>24m | farm, gate, testkit, dotnet |
| B3 |  | **The parent lock grants a later waiter before the first one** | [`parent-lock-grant-order`](design-parent-lock-grant-order.md) |  | 23m<br>23m | batten, landing |
| B4 |  | **A budget finding stands when its farm re-run cannot get a lease** | [`budget-finding-farm-draining`](design-budget-finding-farm-draining.md) |  | 9m<br>9m | gate, farm |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 22h<br>22h | farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Dobby trims the Go build cache by itself** | [`gocache-trim-auto`](design-gocache-trim-auto.md) |  | 43m<br>43m | dobby, cleanup |
