# P0 Root: entries under no project

Rendered 2026-12-06 09:53 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A stale 5-hour reading after its window reset caps an account at two sessions** | [`stale-5h-reading-caps-account`](design-stale-5h-reading-caps-account.md) | darn · light | landing · Finalize | neve | `B [2]` | 39m<br>39m | claude, batten |
| T7 | **The heddle text lym ships says each rule in as few words as it needs**<br>• board-policy first: same rules, far fewer words<br>• `darn: writer opus[medium]` | [`heddle-shipped-tighten`](design-heddle-shipped-tighten.md) | darn · docs | landing · Finalize | neve | `B [2]` | 16m<br>16m | heddle, docs |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 13h<br>13h | orch, heddle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **HEDDLE.md shows an entry that reaches several files once, naming each file**<br>• an agents-file entry looks duplicated in the overview | [`heddle-md-entry-once`](design-heddle-md-entry-once.md) | darn · light | T7 |  |  | 11m<br>11m | heddle |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) | darn · solid |  |  |  | 41m<br>38m | docs |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 14h<br>12h | loom, stencil |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>16h | farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 34m<br>34m | claude |
| E3 |  | **Decision for stale-5h-reading-caps-account: Keep the code: an unrated account with a seven-day reading but no five-hour reading keeps the fallback cap, since the decision's lift rests on a reset five-hour window and such a plan has no five-hour forecast to bound it.** | [`stale-5h-reading-ruling-8d2b15`](design-stale-5h-reading-ruling-8d2b15.md) |  | 21m<br>21m |  |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **A cancelled run with a kept pair still holds a beam.max_runs place** | [`cancelled-pair-holds-run-place`](design-cancelled-pair-holds-run-place.md) |  | 39m<br>39m | dobby, batten |
