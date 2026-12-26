# Board

Rendered 2026-12-26 10:33 UTC; every age below is as of then.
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
| Re-login | `A [1]` 4d 9h left, until Dec 30 19:48 UTC; `B [2]` 1d 23h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 16h<br>16h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (4)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 15h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give a project a goal with checks and a budget that code holds**<br>• A project can carry checks, a budget and an approved goal; the approval covers its feature tasks, and a spent budget starts nothing new | [`project-goal-and-budget`](design-project-goal-and-budget.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | board, dobby, orch |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Let the interactive Discussion interview the operator for a goal project**<br>• For a goal project the interview asks what the operator pictures, writes checks and a budget, and the operator approves the record | [`goal-interview`](design-goal-interview.md) | darn · light | T6 |  |  | 1h<br>1h | loom, stencil |
| T10 | **Start a goal project in one step once its goal is approved**<br>• One step gives the project its own beam, dobby and orch, with auto on for that beam alone | [`goal-project-start`](design-goal-project-start.md) | darn · solid | T6 |  |  | 1h<br>1h | workspaces, dobby, orch |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Evaluate a goal project when its work runs dry, until its goal is reached**<br>• An ordinary task with a fixed brief tries the result, files marked notes, and code settles whether the goal is reached, stuck or out of budget | [`goal-evaluation`](design-goal-evaluation.md) | darn · solid | T10<br>T13 |  |  | 1h<br>15m | dobby, orch, stencil |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (4)

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Measure three and six whole gates at once on Septim**<br>• Whether six run slots hold at 32 threads and 32 GB, and whether more are worth trying | [`septim-six-gates`](design-septim-six-gates.md) | darn · research | U1 |  |  | 16h<br>57m | farm, gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **After a wake from hibernation the orchs get notices that ask for nothing**<br>• The push summary counts sleep as waiting time, and a handed-on question comes with a second mail that says the same | [`wake-notice-flood`](design-wake-notice-flood.md) | darn · solid | T6<br>T12 |  |  | 1h<br>44m | dobby, orch |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | U1 |  |  | 16h<br>57m | dobby, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, the Process Lasso rule removed, and checks of what never ran on Windows | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 16h<br>2m | farm |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (0)

[`csharp-runs`](design-csharp-runs.md) · Age 16h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 16h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 16h<br>16h | report |

## [P0 Root: entries under no project](project-root.md) (19)

Owner `neve`

### Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Name swappable parameters in the C# numerics lens and describe CA1502**<br>• A lens line on arguments that can change places, and a doc section on .NET's complexity rule | [`swappable-params-lens-ca1502`](design-swappable-params-lens-ca1502.md) | darn · light | landing · Finalize | neve | `A [1]` | 16m<br>15m | lenses, dotnet, docs |
| T8 | **Check whether a list of changed symbols would have caught missed defects**<br>• Judge past reviews before anything is built into the review prompts | [`changed-symbols-review-check`](design-changed-symbols-review-check.md) | darn · research | starting · Worktree-Create | neve |  | 1m<br>1m | burler, quarry |
| T9 | **State the threat model on one page**<br>• docs/security.md says what lym defends against, what it does not, and which risks are accepted | [`security-threat-model-page`](design-security-threat-model-page.md) | darn · light | Describe | neve | `A [1]` | 16m<br>16m | docs, pattern |
| T13 | **Leave out darn prompt passages that cannot apply to the run**<br>• Render measurement, .NET and test rules only for a run they can apply to | [`darn-prompt-fitting-passages`](design-darn-prompt-fitting-passages.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 16m<br>16m | darn, stencil |
| T14 | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly-2026w52`](design-flaky-tests-weekly-2026w52.md) | darn · light | Darn-Write | neve | `A [1]` | 15m<br>15m | testkit, gate |
| T15 | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly-202612`](design-docs-check-monthly-202612.md) | darn · light | landing · Finalize | neve | `A [1]` | 15m<br>15m | docs |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Record the decisions on eight old studies**<br>• Set status and outcome in eight open research reports | [`settle-eight-open-studies`](design-settle-eight-open-studies.md) | darn · docs |  | 1 |  | 1m<br>1m | docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Settle where PATTERN texts and the code disagree**<br>• Decide the right side of each mismatch pattern-shorten left, and check two shortened rules | [`pattern-code-disagreements`](design-pattern-code-disagreements.md) | darn · solid | T9 |  |  | 1m<br>1m | pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Give a killed fixture process its own bound to disappear**<br>• A loomcli cleanup test allows a killed process only 100 ms to leave /proc, which a loaded machine exceeds | [`fixture-kill-wait-flake`](design-fixture-kill-wait-flake.md) | darn · light | T7 |  |  | 0m<br>0m | loom, testkit |

### Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>22h | farm |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 9m<br>1m | docs |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Find why the relay once settled no accepted message at its start**<br>• A slackengine bridge test failed once and passed again; the cause was not found, and the test reads the machine own peer links | [`bridge-first-send-flake`](design-bridge-first-send-flake.md) |  | 0m<br>0m | slack |
| B3 |  | **Keep the view server port open while it replaces itself**<br>• The server closes its listener before the re-exec, so another process can take the port and open pages lose it | [`view-reexec-port-gap`](design-view-reexec-port-gap.md) |  | 0m<br>0m | reconcile |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 16m<br>16m | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 16m<br>16m | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 16m<br>16m | docs |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 14h<br>14h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 14h<br>14h | gate, config, farm |
