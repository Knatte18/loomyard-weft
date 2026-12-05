# P0 Root: entries under no project

Rendered 2026-12-05 21:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>1h | farm, dotnet |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>1h | orch |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | T7 |  |  | 1h<br>1h | orch, heddle |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 2h<br>23m | loom, stencil |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>4h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Decision for language-literal-sweep: Accept the deferral: the goal's go-kind bullet ends at the check and its report in the change description, and the four sites reached outside their kind stay exempt in this change.** | [`language-literal-ruling-939346`](design-language-literal-ruling-939346.md) |  | 1m<br>1m |  |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **A gate pass recorded by tree hash spares a repeat run of the same gate** | [`gate-pass-reuse`](design-gate-pass-reuse.md) |  | 1h<br>1h | gate, landing |
