# Board

Rendered 2026-12-16 18:37 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 14d 1h left, until Dec 30 19:48 UTC; `B [2]` 11d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (4)

[`peer-machines`](design-peer-machines.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | landing · Finalize | neve | `A [1]` | 1d<br>1d | farm, cwd, docs, heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Give the farm its own module, and join a peer by starting it**<br>• Pull the farm and peer code into its own Go module with a light test suite, then make joining a peer one start and one approval | [`farm-own-boundary`](design-farm-own-boundary.md) | motif | T10 |  |  | 1h<br>53m | farm |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | motif · light | T10<br>T1 |  |  | 6m<br>5m | farm, deploy |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T10 |  | 10h<br>8m | farm, gate |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Third tenter trial on the sandbox hubs lyt, cs and sbone**<br>• Recheck daily use and cost on lyt, and run steps 1 to 5 on cs and sbone, before loomyard turns tenting on | [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md) | darn · driver | Darn-Write | neve | `B [2]` | 38m<br>38m | shuttle |
| T4 | **Let a run pause and resume runs on its sandbox hubs**<br>• lym tender takes the creel.sandbox_hubs permit, so a driver run pauses, resumes and revives runs on its sandbox hubs itself | [`tender-sandbox-hub-reach`](design-tender-sandbox-hub-reach.md) | darn · light | landing · Finalize | neve | `B [2]` | 19m<br>19m | tender |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make a commit through the git shim fast**<br>• Cut the brokered commit from about 200 ms while keeping it synchronous | [`gitshim-faster-commit`](design-gitshim-faster-commit.md) | darn · solid | T3 |  |  | 38m<br>4m | git |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Run agents on the git shim without the rest of tenting**<br>• A shim state of shuttle.tenting that puts the git shim on PATH with no tenter confinement | [`tenting-shim-only`](design-tenting-shim-only.md) | darn · solid | T3<br>T8 |  |  | 38m<br>4m | shuttle, git |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 | L | **Grant a tented hub's agents its sandbox hubs from creel.sandbox_hubs**<br>• lym grants every tented hub's agents the hubs its creel.sandbox_hubs lists, so they drive runs there without a hand-written policy | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) |  | 3d<br>1m | shuttle |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Format after the gate passes, and remove unused C# imports in the same place** | [`format-after-gate-csharp-imports`](design-format-after-gate-csharp-imports.md) | darn · light | landing · Finalize | neve | `A [1]` | 5h<br>5h | gate, dotnet |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 7m<br>6m | drift, shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 7m<br>6m | shuttle, shed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 7m<br>6m | shed |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
