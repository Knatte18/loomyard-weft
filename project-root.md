# P0 Root: entries under no project

Rendered 2026-12-14 07:18 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Throttle a farm machine for a while with one verb and a reed status-bar toggle** | [`farm-throttle-switch`](design-farm-throttle-switch.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 11h<br>11h | gate, farm, reed |
| T5 | **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler | Sampler-Session | neve | `A [1]` | 16h<br>11h | board, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Start a sampler session on the first step of its brief instead of waiting for the operator** | [`sampler-start-at-once`](design-sampler-start-at-once.md) | darn · speed |  |  |  | 0m<br>0m | stencil, loom |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 14h<br>14h | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Show the farm state and its throttle toggle in the hub view** | [`hub-view-farm-state`](design-hub-view-farm-state.md) | T3<br>T5 |  | 11h<br>11h | board, farm |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 16h<br>15h | shuttle |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Pick which harness gaps and which language the survey ranks to act on**<br>• Operator picks from the harness gap survey ranked gaps and language choice | [`harness-gap-survey-decisions`](design-harness-gap-survey-decisions.md) |  | 11h<br>11h |  |
| F3 |  | **Decide whether the farm tier2 after figure needs more runs**<br>• Farm tier2 after the throttle: one run, 87 s, back at the -p=16 median | [`farm-tier2-throttle-decisions`](design-farm-tier2-throttle-decisions.md) |  | 5m<br>5m |  |
