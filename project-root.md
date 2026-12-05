# P0 Root: entries under no project

Rendered 2026-12-05 19:46 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **The orch sets and lifts parked on the operator's word**<br>• the board refuses the orch a park the operator asked for, which defeats parked | [`orch-can-park`](design-orch-can-park.md) | darn · light | landing · Finalize | neve | `B [2]` | 18m<br>18m | board, orch |
| T9 | **Remove the retired arras recipe from the whole repository**<br>• arras is retired yet still in use, hidden; remove it before jacquard takes its name | [`arras-remove`](design-arras-remove.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 31m<br>31m | shed, loom, board, profiles, config, docs |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | Darn-Write | neve | `B [2]` | 4h<br>2h | farm, gate |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch role per worktree with only the sections its config has active**<br>• role.md and role-autonomy.md render from the resolved config: request-mail sections on demand, one autonomy column, duplicates out | [`orch-role-render-active`](design-orch-role-render-active.md) | darn · solid | T6 |  |  | 1h<br>1h | orch, config |
| T3 | **The board README shows a parked entry and its reason**<br>• list --text shows parked; the Bolt README does not | [`readme-shows-parked`](design-readme-shows-parked.md) | darn · light | T2 |  |  | 17m<br>17m | board |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | T15 |  |  | 1h<br>1h | farm, dotnet |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | T1 |  |  | 1h<br>1h | orch |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2h | farm |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Rename the jacquard recipe to arras**<br>• jacquard is heavy to type; arras is retired and free | [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md) | T9 |  | 1h<br>31m | shed, loom, config, heddle, docs |
| E2 |  | **Raddle-Write gets one review seat, as Describe has**<br>• raddle alone is not good enough; tune it with one review seat, not a perch | [`raddle-review-seat`](design-raddle-review-seat.md) | T9 |  | 26m<br>26m | loom, shed, burler |
| E5 |  | **Decision for language-table-plan: CardCSharpSeeds stays ungated by plan kind: only the dotnet-projects scope kind calls it, and gating it would change a go or none plan's seeds on a dotnet hub against the goal's unchanged behaviour.** | [`language-table-p-ruling-ec18bf`](design-language-table-p-ruling-ec18bf.md) |  |  | 11m<br>11m |  |
| E6 |  | **A gate pass recorded by tree hash spares a repeat run of the same gate** | [`gate-pass-reuse`](design-gate-pass-reuse.md) |  |  | 0m<br>0m | gate, landing |
