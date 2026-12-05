# P0 Root: entries under no project

Rendered 2026-12-05 17:01 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Cap the piecer session's context at its launch** | [`piecer-context-cap`](design-piecer-context-cap.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | dobby, shuttle |
| T10 | **A window placed inside an area does not move** | [`area-window-placement-off`](design-area-window-placement-off.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | termwindow |
| T13 | **Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward** | [`orch-exit-stops-or-relaunches`](design-orch-exit-stops-or-relaunches.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3h<br>52m | orch, reed |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light |  | 1 |  | 5h<br>3h | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **A resumed orch session gets the role and note injection again** | [`orch-resume-skips-role-inject`](design-orch-resume-skips-role-inject.md) | darn · light | T13 |  |  | 47m<br>47m | orch, shuttle |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **TestConfigOverRealHub board --set case fails now and then in a landing gate** | [`configcli-board-set-flake`](design-configcli-board-set-flake.md) | darn · light | T5 |  |  | 27m<br>10m | config |
| T11 | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) | darn · solid | T6<br>T14 |  |  | 4h<br>10m | claude, shuttle |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **farmserve TestUpdate active-run case fails now and then in a landing gate** | [`farmserve-update-grant-flake`](design-farmserve-update-grant-flake.md) | darn · light | T26 |  |  | 28m<br>10m | farm |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | T2<br>T26<br>T5<br>T23 |  |  | 1h<br>5m | farm, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2d | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) |  | 5h<br>3h | gate |
