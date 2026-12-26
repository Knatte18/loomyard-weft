# Board

Rendered 2026-12-26 09:14 UTC; every age below is as of then.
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
| Re-login | `A [1]` 4d 10h left, until Dec 30 19:48 UTC; `B [2]` 2d left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 15h<br>15h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (8)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 14h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Add the groundwork profile, whose run turns its entry into a dossier note**<br>• A study of whether something can and should be built stores its report on the board as a dossier, and lands no code | [`groundwork-dossier`](design-groundwork-dossier.md) | darn · light |  | 1 |  | 0m<br>0m | board, profiles, darn, dobby |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give a project a goal with checks and a budget that code holds**<br>• A project can carry checks, a budget and an approved goal; the approval covers its feature tasks, and a spent budget starts nothing new | [`project-goal-and-budget`](design-project-goal-and-budget.md) | darn · solid | T4 |  |  | 0m<br>0m | board, dobby, orch |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Let the interactive Discussion interview the operator for a goal project**<br>• For a goal project the interview asks what the operator pictures, writes checks and a budget, and the operator approves the record | [`goal-interview`](design-goal-interview.md) | darn · light | T6 |  |  | 0m<br>0m | loom, stencil |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Start a goal project in one step once its goal is approved**<br>• One step gives the project its own beam, dobby and orch, with auto on for that beam alone | [`goal-project-start`](design-goal-project-start.md) | darn · solid | T6 |  |  | 0m<br>0m | workspaces, dobby, orch |
| T12 | `draft` **Evaluate a goal project when its work runs dry, until its goal is reached**<br>• An ordinary task with a fixed brief tries the result, files marked notes, and code settles whether the goal is reached, stuck or out of budget | [`goal-evaluation`](design-goal-evaluation.md) | darn · solid | T10 |  |  | 0m<br>0m | dobby, orch, stencil |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A Go repository with a go.mod but no package yet cannot pass its Finalize gate**<br>• go vet ./... exits 1 with no packages to vet; a repository with no code yet should run no gate | [`gate-go-module-no-package`](design-gate-go-module-no-package.md) |  | 1m<br>0m | gate, landing |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) |  | 14h<br>12h |  |
| F3 |  | **Decide the open points of goal-driven projects from the study**<br>• What the operator has decided about goal-driven projects, and what is still open | [`goal-driven-research-decisions`](design-goal-driven-research-decisions.md) |  | 14h<br>5m | orch, workspaces |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (7)

[`unattended-nights`](design-unattended-nights.md) · Age 8d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **After a wake from hibernation the orchs get notices that ask for nothing**<br>• The push summary counts sleep as waiting time, and a handed-on question comes with a second mail that says the same | [`wake-notice-flood`](design-wake-notice-flood.md) | darn · solid |  |  |  | 39m<br>38m | dobby, orch |
| T3 | `draft` `parked` **Break runs on purpose in lyt and see what recovers by itself**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | U1 |  |  | 15h<br>14h | dobby, farm |
| T5 | `draft` `parked` **Measure three and six whole gates at once on Septim**<br>• **Parked**: details are planned with the operator first (operator, 2026-12-25)<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | U1 |  |  | 15h<br>15h | farm, gate |
| T8 | `draft` **A farm held to fewer CPUs runs slowly and stops runs on false CPU cost findings**<br>• Gaming mode holds the farm in Windows alone; hold it in Linux too, and judge no CPU cost under a limit | [`farm-cpu-baseline-noise`](design-farm-cpu-baseline-noise.md) | darn · solid |  |  |  | 13h<br>12h | gate, farm |
| T9 | `draft` **A run halts at Land when another run is landing in the same seconds**<br>• The pull after a landing reads another run's commit that is not pushed yet as a diverged branch, and halts the run | [`land-pull-in-flight-landing`](design-land-pull-in-flight-landing.md) | darn · solid |  |  |  | 12h<br>12h | landing, fabric |
| T11 | `draft` **The batten tackler does not start when no trace directory resolves**<br>• Two empty log paths fail the tackler's prompt, so a stop it could have settled goes to the orch | [`tackler-empty-trace-markers`](design-tackler-empty-trace-markers.md) | darn · light |  |  |  | 12h<br>12h | batten, shed |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, and the Process Lasso rule removed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 14h<br>13h | farm |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (1)

[`csharp-runs`](design-csharp-runs.md) · Age 15h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F5 |  | **Decide what follows from the C# farm trial**<br>• C# gates work on the farm with new packages and the trial faults are fixed; which host C# runs should use is still to decide | [`csharp-farm-trial-decisions`](design-csharp-farm-trial-decisions.md) |  | 12h<br>18m | farm, dotnet |

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 15h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 15h<br>15h | report |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Delete the raw data of finished studies from docs/research, and commit only reports**<br>• 43 of about 54 MB in docs/research are raw tables of studies already acted on; delete them, and have a study commit its report alone | [`research-raw-data-cleanup`](design-research-raw-data-cleanup.md) | darn · solid | Darn-Write | neve | `A [1]` | 7m<br>7m | docs, darn |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>21h | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 13h<br>13h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 13h<br>12h | gate, config, farm |
