# P0 Root: entries under no project

Rendered 2026-12-05 20:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | landing · Finalize | neve | `B [2]` | 4h<br>3h | farm, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Rename the jacquard recipe to arras**<br>• jacquard is heavy to type; arras is retired and free | [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md) | darn · speed | T12<br>T15 |  |  | 2h<br>16m | shed, loom, config, heddle, docs |

## Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | T15<br>T6 |  |  | 1h<br>36m | farm, dotnet |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | T6 |  |  | 1h<br>36m | orch |
| T9 | **Raddle-Write gets one review seat, as Describe has**<br>• raddle alone is not good enough; tune it with one review seat, not a perch | [`raddle-review-seat`](design-raddle-review-seat.md) | darn · light | T6 |  |  | 1h<br>3m | loom, shed, burler |
| T13 | **A gate pass recorded by tree hash spares a repeat run of the same gate** | [`gate-pass-reuse`](design-gate-pass-reuse.md) | darn · solid | T6<br>T15 |  |  | 41m<br>3m | gate, landing |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | T7<br>T6 |  |  | 8m<br>3m | orch, heddle |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>3h | farm |

## Enhancements (8)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for area-enabled-switch: In scope, option (a): rewrite the `Local files` bullet at pattern/PATTERN-config-layers.md:66-67 so that it keeps the area file outside every layer, read only by internal/areaengine from outside the area, and says the hub-wide `area.enabled` switch is the one hub-layer area setting, which internal/areaengine reads with no symbolic link followed. Land that text in this diff, since the board entry asks for the switch in the hub's config.** | [`area-enabled-swi-ruling-4737cf`](design-area-enabled-swi-ruling-4737cf.md) |  | 11m<br>11m |  |
| E3 |  | **Decision for area-enabled-switch: Accepted, option (a): with the switch on, the hub's tmux server boots only through the supervisor inside its area. From a host shell, lym beam start keeps refusing and names lym area start and lym reed attach. That meets the entry's "boots inside its area through the supervisor".** | [`area-enabled-swi-ruling-98bf44`](design-area-enabled-swi-ruling-98bf44.md) |  | 11m<br>0m |  |
| E4 |  | **Decision for area-enabled-switch: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area after its next start until its switch is on, and lym area start refuses until then and names the switch.** | [`area-enabled-swi-ruling-1237b4`](design-area-enabled-swi-ruling-1237b4.md) |  | 11m<br>11m |  |
| E5 |  | **Decision for area-enabled-switch: Accepted, option (a): the guard keeps host-shell lym writes out of an area hub's tree, which agents write. The area stays off-switchable by removing the area file from a host shell, or by a write from a pane of the hub's server, as the change description records.** | [`area-enabled-swi-ruling-ced822`](design-area-enabled-swi-ruling-ced822.md) |  | 11m<br>11m |  |
| E8 |  | **Decision for orch-role-render-active: Accept the reached size (orch-role.md 44,672 to 36,553 bytes, plus the autonomy column cut) as the board entry's own per-task pointer rule makes it; the half-the-bytes figure is an aim, not a requirement.** | [`orch-role-render-ruling-066a9e`](design-orch-role-render-ruling-066a9e.md) |  | 10m<br>10m |  |
| E10 |  | **Decision for orch-role-render-active: Accept the reached size (orch-role.md 44,672 to 36,553 bytes, role-autonomy.md 22,472 to 20,545 bytes before rows are left out), which the board entry's own per-task pointer rule caps; the half-the-bytes figure is an aim, not a requirement.** | [`orch-role-render-ruling-0594ea`](design-orch-role-render-ruling-0594ea.md) |  | 8m<br>8m |  |
| E11 |  | **Decision for area-enabled-switch: Accepted, option (a): with the switch on, the hub's tmux server boots only through the supervisor inside its area; from a host shell lym beam start keeps refusing and names lym area start and lym reed attach, which meets the entry's "boots inside its area through the supervisor".** | [`area-enabled-swi-ruling-da9cef`](design-area-enabled-swi-ruling-da9cef.md) |  | 5m<br>0m |  |
| E13 |  | **Decision for area-enabled-switch: Accepted, option (a): the guard keeps host-shell lym writes out of an area hub's tree, and the area can still be turned off by removing the area file from a host shell or by a write from a pane of the hub's server, as the change description records.** | [`area-enabled-swi-ruling-e9c548`](design-area-enabled-swi-ruling-e9c548.md) |  | 5m<br>5m |  |
