# P0 Root: entries under no project

Rendered 2026-12-05 14:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shell guard denies rm -rf of a tmp path whole but allows rm -r** | [`shellguard-rm-rf-vs-rm-r`](design-shellguard-rm-rf-vs-rm-r.md) | darn · light | landing · Finalize | neve | `B [2]` | 21m<br>21m | process |
| T2 | **Reading a long gate target list still costs the second symptom of issue #394** | [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md) | darn · light | halted · Finalize | neve | `B [2]` | 2h<br>1h | gate |
| T6 | **Research entry leaves unclear who runs trial programs and from where** | [`research-entry-who-runs-trials`](design-research-entry-who-runs-trials.md) | darn · light | Code-Bouncer | neve | `B [2]` | 21m<br>21m | stencil, shuttle, process |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **lym beam start relaunching the orch from the orch's own pane leaves the hub with no orch** | [`beam-start-kills-own-orch`](design-beam-start-kills-own-orch.md) | darn · solid |  | 2 |  | 6m<br>3m | orch, reed |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure farm run time before and after the shared build store** | [`farm-build-store-timing`](design-farm-build-store-timing.md) | darn · research | T2 |  |  | 2h<br>1h | farm, gate |
| T24 | **lym gate test refuses every call when the hub declares no gate.tiers.tier0** | [`gate-test-refuses-without-tier0`](design-gate-test-refuses-without-tier0.md) | darn · light | T2 |  |  | 1h<br>8m | gate, burler |
| T25 | **Finalize blocks on an uncommitted edit a review agent left, and no role of the run may commit or drop it** | [`finalize-uncommitted-leftover`](design-finalize-uncommitted-leftover.md) | darn · solid | T10 |  |  | 57m<br>36m | landing, shed, burler |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Farm: a refused build rerun turns void after the build, and two hubs replace each other's farm server** | [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md) | darn · solid | T2<br>T13 |  |  | 2h<br>1h | farm, gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) | darn · light | T2<br>T13<br>T3 |  |  | 2h<br>1h | gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light | T2<br>T13<br>T3<br>T22 |  |  | 2h<br>1h | gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2d | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 4h<br>30m | farm, gate, testkit, dotnet |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Wait: quarry tags v0.5.0 with its Python glyph alphabet** | [`quarry-v050-tagged`](design-quarry-v050-tagged.md) |  | 2h<br>2h | quarry |
| E3 |  | **Decision for report-landed-extract-hangs: Accept the gap; the indexed slugs the board entry names now list and extract in under a second, and the tens of seconds left on older derived slugs is out of this task's fix.** | [`report-landed-ex-ruling-d9ca91`](design-report-landed-ex-ruling-d9ca91.md) |  | 3m<br>3m |  |

## Features (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |
| F2 |  | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) |  | 1h<br>1h | claude, shuttle |
| F3 |  | **Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward** | [`orch-exit-stops-or-relaunches`](design-orch-exit-stops-or-relaunches.md) |  | 51m<br>51m | orch, reed |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **lym report landed --extract spins at full CPU and writes nothing** | [`report-landed-extract-hangs`](design-report-landed-extract-hangs.md) |  | 2h<br>2h | report |
