# P0 Root: entries under no project

Rendered 2026-12-06 09:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | landing · Finalize | neve | `B [2]` | 14h<br>12h | orch |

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

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) |  | 14h<br>13h | farm, dotnet |
