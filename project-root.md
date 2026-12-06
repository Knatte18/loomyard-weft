# P0 Root: entries under no project

Rendered 2026-12-06 09:14 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | landing · Finalize | neve | `A [1]` | 14h<br>12h | orch |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | T7 |  |  | 12h<br>12h | orch, heddle |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 13h<br>11h | loom, stencil |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>16h | farm |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A stale 5-hour reading after its window reset caps an account at two sessions** | [`stale-5h-reading-caps-account`](design-stale-5h-reading-caps-account.md) |  | 0m<br>0m | claude, batten |
| B2 |  | **A cancelled run with a kept pair still holds a beam.max_runs place** | [`cancelled-pair-holds-run-place`](design-cancelled-pair-holds-run-place.md) |  | 0m<br>0m | dobby, batten |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) |  | 2m<br>2m |  |
| E3 |  | **Decision for area-session-folders: Keep every prime session hub-wide. Name the reason in NarrowsToPair's doc comment and in docs/overview.md - a prime session's verbs create, start, land and remove the hub's task worktrees and act across them, so they need the hub's domain.** | [`area-session-fol-ruling-e6dba8`](design-area-session-fol-ruling-e6dba8.md) |  | 2m<br>2m |  |
| E4 |  | **Decision for area-session-folders: Keep the whole-Bolt-checkout grant with write. State in SessionPlaces.Bolt's doc comment and in docs/overview.md that a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout.** | [`area-session-fol-ruling-0648bf`](design-area-session-fol-ruling-0648bf.md) |  | 2m<br>2m |  |
