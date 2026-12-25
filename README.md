# Board

Rendered 2026-12-25 20:21 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **auto** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm** |
| Intake | every `60` min, triage wait `1` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 4d 23h left, until Dec 30 19:48 UTC; `B [2]` 2d 13h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 2h<br>2h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (2)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 1h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) |  | 1h<br>53m |  |
| F3 |  | **Decide the open points of goal-driven projects from the study**<br>• Eight decisions the study asks for, and four findings that change the design | [`goal-driven-research-decisions`](design-goal-driven-research-decisions.md) |  | 1h<br>1h | orch, workspaces |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (6)

[`unattended-nights`](design-unattended-nights.md) · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` `parked` **Break runs on purpose in lyt and see what recovers by itself**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | U1<br>T10 |  |  | 2h<br>1h | dobby, farm |
| T5 | `draft` `parked` **Measure three and six whole gates at once on Septim**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | U1 |  |  | 2h<br>2h | farm, gate |
| T8 | `draft` **A farm held to fewer CPUs stops runs on false CPU cost findings**<br>• CPU seconds on a farm depend on how many CPUs it gets, yet the cost baseline judges them as if they were the change's | [`farm-cpu-baseline-noise`](design-farm-cpu-baseline-noise.md) | darn · solid |  |  |  | 19m<br>10m | gate, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, and the Process Lasso rule removed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 1h<br>52m | farm |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A run halts at Land when another run is landing in the same seconds**<br>• The pull after a landing reads another run's commit that is not pushed yet as a diverged branch, and halts the run | [`land-pull-in-flight-landing`](design-land-pull-in-flight-landing.md) |  | 0m<br>0m | landing, fabric |
| B4 |  | **The batten tackler does not start when no trace directory resolves**<br>• Two empty log paths fail the tackler's prompt, so a stop it could have settled goes to the orch | [`tackler-empty-trace-markers`](design-tackler-empty-trace-markers.md) |  | 0m<br>0m | batten, shed |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (8)

[`csharp-runs`](design-csharp-runs.md) · Age 2h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Run C# gates on the farm, with NuGet packages a run adds**<br>• Real C# runs in cs with every gate on Septim, adding ordinary, native and code-generating packages | [`csharp-farm-trial`](design-csharp-farm-trial.md) | darn · research | Darn-Write | neve | `A [1]` | 26m<br>26m | dotnet, farm |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A gate call naming several .NET test projects runs them all, and a failed tier shows its error line**<br>• dotnet test takes one project, so a gate call naming two fails, and the failure report hides the MSBuild error | [`dotnet-gate-several-projects`](design-dotnet-gate-several-projects.md) | darn · light | T10 |  |  | 53m<br>53m | dotnet, gate |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **A landing gate that rewrites packages.lock.json halts the run**<br>• The batch gate's restore changes tracked lock files, so the worktree cannot go back on its branch | [`batch-gate-lock-file-halt`](design-batch-gate-lock-file-halt.md) | darn · light |  |  |  | 1m<br>0m | landing, dotnet |
| T2 | `draft` **Each NuGet restore on the farm spends about 6 s on an audit it cannot make**<br>• The vulnerability audit asks nuget.org, which a farm run cannot reach, and leaves NU1900 warnings | [`farm-nuget-audit-offline`](design-farm-nuget-audit-offline.md) | darn · light |  |  |  | 1m<br>0m | farm, dotnet |

### Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **A gate pinned to the farm runs locally when a .NET project is not restored**<br>• --host farm and beam.gate_host farm fall back to this machine, exit 0, for want of a dotnet restore | [`farm-gate-unrestored-local`](design-farm-gate-unrestored-local.md) |  | 1m<br>1m | gate, farm, dotnet |
| B3 |  | **Local .NET gates leave on the workload check tied to the CLR crash**<br>• dotnet test aborted with 0x80131506 in a gate on Neve; the farm turns the check off, a local gate does not | [`dotnet-workload-check-local-gate`](design-dotnet-workload-check-local-gate.md) |  | 1m<br>1m | gate, dotnet, process |
| B5 |  | **A failed build on the farm reports only its last error**<br>• Three NU1008 errors in three projects, and the failure report named one per tier | [`farm-build-errors-last-only`](design-farm-build-errors-last-only.md) |  | 1m<br>1m | gate, farm, dotnet |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F5 |  | **Decide what follows from the C# farm trial**<br>• C# gates work on the farm with new packages; which hosts C# runs should use, and which faults come first | [`csharp-farm-trial-decisions`](design-csharp-farm-trial-decisions.md) | T7 |  | 1m<br>1m | farm, dotnet |

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 2h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 2h<br>2h | report |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Weave stops: merge the parent for a missing cost baseline, and name the failed verify step** | [`weave-batch-gate-parent-merge`](design-weave-batch-gate-parent-merge.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | weaver, gate |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>8h | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 22m<br>13m | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 13m<br>5m | gate, config, farm |
