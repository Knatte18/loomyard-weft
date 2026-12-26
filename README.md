# Board

Rendered 2026-12-26 17:56 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **B** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 28d 19h left, until Jan 24 13:50 UTC; `B [2]` 29d 13h left, until Jan 25 07:50 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 11d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 1d<br>1d | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (3)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 23h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Run the first goal project, the game Snake, in lyt on a dev build**<br>• From the interview with the operator to a reached goal, and every place a person had to step in | [`snake-goal-trial`](design-snake-goal-trial.md) | darn · driver | Darn-Write | neve | `A [1]` | 2h<br>2h | workspaces, dobby |
| T13 | **End the asking state when a permission dialog ends**<br>• An agent that works on after a dialog still reads as asking until its turn ends | [`ask-state-outlives-dialog`](design-ask-state-outlives-dialog.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>56m | shuttle, claude |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Take a goal project's setup steps before its first task**<br>• A step the interview finds, such as the gate for the new code, stands in the project, its orch hears of it at the start, and the first task waits on it | [`goal-setup-step-first`](design-goal-setup-step-first.md) | darn · solid |  |  |  | 1h<br>1h | dobby, board |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (3)

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver | T1 |  |  | 1d<br>2h | dobby, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script, the thread count and gaming mode into use**<br>• A deploy, one run of the new Windows script, the Process Lasso rule removed, 24 threads chosen in the farm window, and any games that need more room listed | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 23h<br>2h | farm |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) |  | 5h<br>43m | farm, gate |

## [P4 One hub supports several languages](project-hub-several-languages.md) (1)

[`hub-several-languages`](design-hub-several-languages.md) · Age 21h · Owner `neve`

Each test tier gets its own language and build, so a change runs only the tests it reaches in each language

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Test-first per language, and add a language to a hub**<br>• A fix counts as tested in its own language, and a preset adds tiers beside the first | [`second-language-setup`](design-second-language-setup.md) | darn · solid | Darn-Write | neve | `B [2]` | 3h<br>3h | gate, config, docs |

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 1d · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 1d<br>1d | report |

## [P0 Root: entries under no project](project-root.md) (10)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Take in an account usage that falls before its reset**<br>• lym keeps the highest usage it has seen in a window, so an early reset of the quota leaves a too high figure and the account pick chooses wrong. | [`usage-drop-within-window`](design-usage-drop-within-window.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 11m<br>11m | claude, shuttle |
| T5 | **Keep a dev build away from the desktop launchers**<br>• A dev build that starts one hub rewrites every desktop launcher to itself, so a click on another hub starts that hub with the dev build. | [`dev-build-leaves-launchers`](design-dev-build-leaves-launchers.md) | darn · light | Darn-Write | neve | `B [2]` | 3m<br>3m | desktop, dobby |
| T11 | **Refuse a push whose content holds a secret**<br>• The check reads file names only, and a raw push by the orch passes none | [`risk-secret-content`](design-risk-secret-content.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>1h | fabric |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Bound the key files an unknown caller can leave**<br>• Behind a Windows port proxy any caller leaves one key file per name | [`risk-peer-key-files`](design-risk-peer-key-files.md) | darn · solid | T11 |  |  | 1h<br>1h | farm |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Refuse a dev build that would rewrite a hub it was not meant for**<br>• A dev build started in a hub that is not its sandbox reconciles and commits that hub's config; it is to refuse instead. | [`dev-build-spares-other-hubs`](design-dev-build-spares-other-hubs.md) | darn · solid | T5 |  |  | 0m<br>0m | config, dobby |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>7h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 7h<br>7h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-weekly`](design-docs-check-weekly.md) |  | 7h<br>7h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-weekly`](design-open-studies-weekly.md) |  | 7h<br>7h | docs |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Merge the sandbox repositories into one with every language, sbone apart**<br>• **Parked**: not now (operator, 2026-12-25)<br>• One shared sandbox hub for all languages; the one-repository sandbox stays its own | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | P4 |  | 21h<br>3h | testkit |
