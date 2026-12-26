# Board

Rendered 2026-12-26 12:45 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **auto** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 29d 1h left, until Jan 24 13:50 UTC; `B [2]` 29d 19h left, until Jan 25 07:50 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 18h<br>18h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (2)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 18h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Turn auto off for a goal beam when its goal is reached** | [`goal-project-sta-followup-808d44`](design-goal-project-sta-followup-808d44.md) | darn · light | T2 |  |  | 1h<br>1h | dobby |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | `draft` **Halt an evaluation run whose branch changes a repository path** | [`goal-evaluation-followup-0364af`](design-goal-evaluation-followup-0364af.md) | darn · solid |  |  |  | 10m<br>9m | darn, loom, profiles |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (7)

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Let the farm keep a hub's files on disk, by default**<br>• Disk by default, RAM for the hub that asks; one day unused and it goes | [`farm-disk-storage`](design-farm-disk-storage.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | farm, gate |
| T2 | **After a wake from hibernation the orchs get notices that ask for nothing**<br>• The push summary counts sleep as waiting time, and a handed-on question comes with a second mail that says the same | [`wake-notice-flood`](design-wake-notice-flood.md) | darn · solid | Darn-Write | neve | `A [1]` | 4h<br>36m | dobby, orch |
| T5 | **Measure three and six whole gates at once on Septim**<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | Darn-Write | neve | `A [1]` | 18h<br>37m | farm, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver |  |  |  | 18h<br>22m | dobby, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, the Process Lasso rule removed, and checks of what never ran on Windows | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 18h<br>2h | farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) | T1 |  | 0m<br>0m | farm, gate |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide how many whole gates Septim runs at once**<br>• Three whole gates fit on Septim, six do not: set the limit, and decide whether more are worth the memory | [`septim-six-gates-decisions`](design-septim-six-gates-decisions.md) | T5 |  | 0m<br>0m |  |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (0)

[`csharp-runs`](design-csharp-runs.md) · Age 18h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 18h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 18h<br>18h | report |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Let Describe read the earlier description it replaces**<br>• The prompt lists no earlier description, so the agent stops to ask for it | [`describe-reads-earlier-text`](design-describe-reads-earlier-text.md) | darn · light | T2 |  |  | 1h<br>1h | landing, stencil |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 2h<br>2h | docs |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 2h<br>2h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 2h<br>2h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 2h<br>2h | docs |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 16h<br>16h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 16h<br>16h | gate, config, farm |
