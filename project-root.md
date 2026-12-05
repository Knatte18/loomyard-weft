# P0 Root: entries under no project

Rendered 2026-12-05 13:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **B** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Adding a language is one config entry plus quarry's glyph alphabet** | [`language-as-config`](design-language-as-config.md) | motif | Discussion-Write | neve | `B [2]` | 11m<br>11m | gate, farm, parsers, loom, quarry, config |
| T2 | **Reading a long gate target list still costs the second symptom of issue #394** | [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 1h<br>13m | gate |
| T5 | **An implementer reads every file a long card target list names** | [`webster-card-target-read-cost`](design-webster-card-target-read-cost.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 11m<br>4m | weaver, webster, stencil |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **A run window still opens on the active desktop and only later moves, if at all, to its own desktop and tile** | [`window-spawns-on-active-desktop`](design-window-spawns-on-active-desktop.md) | darn · solid |  | 1 |  | 2m<br>2m | termwindow |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure farm run time before and after the shared build store** | [`farm-build-store-timing`](design-farm-build-store-timing.md) | darn · research | T2 |  |  | 1h<br>13m | farm, gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Farm: a refused build rerun turns void after the build, and two hubs replace each other's farm server** | [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md) | darn · solid | T2<br>T13 |  |  | 1h<br>13m | farm, gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) | darn · light | T2<br>T13<br>T3 |  |  | 1h<br>13m | gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light | T2<br>T13<br>T3<br>T22 |  |  | 1h<br>13m | gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1d | shuttle |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 3h<br>1h | farm, gate, testkit, dotnet |
| B7 |  | **lym report landed --extract spins at full CPU and writes nothing** | [`report-landed-extract-hangs`](design-report-landed-extract-hangs.md) |  | 1h<br>1h | report |
| B8 |  | **lym config --set key="" stores two quote characters instead of an empty value** | [`config-set-empty-string-quotes`](design-config-set-empty-string-quotes.md) |  | 53m<br>53m | cli |
| B9 |  | **lym gate test refuses every call when the hub declares no gate.tiers.tier0** | [`gate-test-refuses-without-tier0`](design-gate-test-refuses-without-tier0.md) |  | 21m<br>21m | gate |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Wait: quarry tags v0.5.0 with its Python glyph alphabet** | [`quarry-v050-tagged`](design-quarry-v050-tagged.md) |  | 1h<br>1h | quarry |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |
| F2 |  | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) |  | 38m<br>38m | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **At full the arbiter rules closed-scope decision findings and grants one extra round at the hard cap** | [`full-arbiter-rulings`](design-full-arbiter-rulings.md)<br>[Sketch](decision-full-arbiter-rulings.md) |  | 1h<br>1h | arbiter, burler, loom, shed, stencil, batten |
