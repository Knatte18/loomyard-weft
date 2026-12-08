# P0 Root: entries under no project

Rendered 2026-12-08 12:04 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Make the dobby event-driven: it polls and uses about 15 % of a core while mostly waiting** | [`dobby-cpu-cost`](design-dobby-cpu-cost.md) | darn · solid | Darn-Write | neve | `B [2]` | 38m<br>37m | dobby |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 2h<br>2h | gate, landing, dotnet |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Turn off the dotnet SDK workload update check in farm and fixture runs** | [`dotnet-workload-notify-off`](design-dotnet-workload-notify-off.md) | darn · docs |  | 1 |  | 10m<br>10m | farm, dotnet |
| T4 | **Status line names the account as A [1], not account1** | [`statusline-account-name`](design-statusline-account-name.md) | darn · speed |  | 2 |  | 5m<br>5m | claude |

## Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  |  | 2d<br>20h | codex, claude |
| R3 |  | **Measure the prime dobby CPU once the shared go-git object store is installed**<br>• Sample the prime dobby with runs in flight after the landed lym is installed, to get the after figures of dobby-cpu-cost. | [`dobby-cpu-after-shared-store`](design-dobby-cpu-after-shared-store.md) | T3 |  | 0m<br>0m |  |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Skip a narrowed .NET tier whose filter selects none of the closure's classes** | [`finalize-gate-sc-followup-6043ca`](design-finalize-gate-sc-followup-6043ca.md) |  | 7m<br>7m | gate, dotnet, landing |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 16h<br>16h | gate |
