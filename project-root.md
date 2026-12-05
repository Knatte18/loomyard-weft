# P0 Root: entries under no project

Rendered 2026-12-05 20:00 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch role per worktree with only the sections its config has active**<br>• role.md and role-autonomy.md render from the resolved config: request-mail sections on demand, one autonomy column, duplicates out | [`orch-role-render-active`](design-orch-role-render-active.md) | darn · solid | Darn-Write | neve | `B [2]` | 2h<br>1h | orch, config |
| T9 | **Remove the retired arras recipe from the whole repository**<br>• arras is retired yet still in use, hidden; remove it before jacquard takes its name | [`arras-remove`](design-arras-remove.md) | darn · solid | landing · Finalize | neve | `B [2]` | 45m<br>44m | shed, loom, board, profiles, config, docs |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 4h<br>3h | farm, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Rename the jacquard recipe to arras**<br>• jacquard is heavy to type; arras is retired and free | [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md) | darn · speed | T1<br>T9<br>T12<br>T13<br>T15 |  |  | 1h<br>9m | shed, loom, config, heddle, docs |

## Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **The board README shows a parked entry and its reason**<br>• list --text shows parked; the Bolt README does not | [`readme-shows-parked`](design-readme-shows-parked.md) | darn · light | T6 |  |  | 30m<br>8m | board |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | T15<br>T6 |  |  | 1h<br>8m | farm, dotnet |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | T1<br>T6 |  |  | 1h<br>8m | orch |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2h | farm |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Raddle-Write gets one review seat, as Describe has**<br>• raddle alone is not good enough; tune it with one review seat, not a perch | [`raddle-review-seat`](design-raddle-review-seat.md) | T9 |  | 39m<br>39m | loom, shed, burler |
| E6 |  | **A gate pass recorded by tree hash spares a repeat run of the same gate** | [`gate-pass-reuse`](design-gate-pass-reuse.md) |  |  | 13m<br>13m | gate, landing |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **The orch sets and lifts parked on the operator's word**<br>• the board refuses the orch a park the operator asked for, which defeats parked | [`orch-can-park`](design-orch-can-park.md) |  | 32m<br>32m | board, orch |
