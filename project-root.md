# P0 Root: entries under no project

Rendered 2026-12-06 09:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A stale 5-hour reading after its window reset caps an account at two sessions** | [`stale-5h-reading-caps-account`](design-stale-5h-reading-caps-account.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 13m<br>13m | claude, batten |
| T4 | **A cancelled run with a kept pair still holds a beam.max_runs place** | [`cancelled-pair-holds-run-place`](design-cancelled-pair-holds-run-place.md) | darn · light | landing · Finalize | neve | `B [2]` | 13m<br>13m | dobby, batten |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light |  | 2 |  | 13h<br>13h | orch, heddle |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) | darn · solid |  |  |  | 16m<br>12m | docs |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 14h<br>12h | loom, stencil |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>16h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 9m<br>9m | claude |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) |  | 14h<br>12h | orch |
