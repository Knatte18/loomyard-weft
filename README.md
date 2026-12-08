# Board

Rendered 2026-12-08 12:21 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **3** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 A closed area per hub: lym confined by tenter, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 12d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **lym calls tenter for the area confinement**<br>• Add tenter at its tagged version, hand it lym full grant list at every start, and keep the list where the area cannot write it. | [`lym-calls-tenter`](design-lym-calls-tenter.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>51m | reed, config |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T2 |  | 1d<br>2h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | T2 |  | 3h<br>53m | shuttle, claude |
| E3 |  | **Narrow the area's creel directory rule to sockets** | [`lym-calls-tenter-followup-083fbf`](design-lym-calls-tenter-followup-083fbf.md) |  |  | 2m<br>2m | config |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Turn off the dotnet SDK workload update check in farm and fixture runs** | [`dotnet-workload-notify-off`](design-dotnet-workload-notify-off.md) | darn · docs | starting · Worktree-Create | neve |  | 27m<br>27m | farm, dotnet |
| T3 | **Make the dobby event-driven: it polls and uses about 15 % of a core while mostly waiting** | [`dobby-cpu-cost`](design-dobby-cpu-cost.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 55m<br>53m | dobby |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Status line names the account as A [1], not account1** | [`statusline-account-name`](design-statusline-account-name.md) | darn · speed |  | 1 |  | 21m<br>21m | claude |
| T5 | **Window placement: count from the parent orch window, open in the background** | [`kwin-anchor-prime-window`](design-kwin-anchor-prime-window.md) | darn · solid |  | 2 |  | 12m<br>6m | desktop, reed |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>20h | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Skip a narrowed .NET tier whose filter selects none of the closure's classes** | [`finalize-gate-sc-followup-6043ca`](design-finalize-gate-sc-followup-6043ca.md) |  | 24m<br>24m | gate, dotnet, landing |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 17h<br>17h | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T8 | **Finalize gate never narrows: a one-line change runs every landing tier whole** | [`finalize-gate-scales-with-change`](design-finalize-gate-scales-with-change.md) |  | 2h<br>2h | gate, landing, dotnet |
