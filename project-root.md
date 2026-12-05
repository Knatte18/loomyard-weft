# P0 Root: entries under no project

Rendered 2026-12-05 17:24 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Cap the piecer session's context at its launch** | [`piecer-context-cap`](design-piecer-context-cap.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | dobby, shuttle |
| T14 | **A resumed orch session gets the role and note injection again** | [`orch-resume-skips-role-inject`](design-orch-resume-skips-role-inject.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | orch, shuttle |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 5h<br>4h | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) | darn · solid | T6<br>T14 |  |  | 4h<br>33m | claude, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **TestConfigOverRealHub board --set case fails now and then in a landing gate** | [`configcli-board-set-flake`](design-configcli-board-set-flake.md) | darn · light | T5 |  |  | 51m<br>33m | config |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **farmserve TestUpdate active-run case fails now and then in a landing gate** | [`farmserve-update-grant-flake`](design-farmserve-update-grant-flake.md) | darn · light | T26 |  |  | 51m<br>33m | farm |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | T2<br>T26<br>T5<br>T23 |  |  | 1h<br>28m | farm, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>18m | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2d | shuttle |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for gateslot-kwinplace-landing-flake: Accept the test gap: the recreated-ticket removal in heldTickets gets a recorded No test seam entry, not a test-only seam between the listing stat and the lock.** | [`gateslot-kwinpla-ruling-207d86`](design-gateslot-kwinpla-ruling-207d86.md) |  | 0m<br>0m |  |
