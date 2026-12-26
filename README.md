# Board

Rendered 2026-12-26 14:38 UTC; every age below is as of then.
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
| Re-login | `A [1]` 28d 23h left, until Jan 24 13:50 UTC; `B [2]` 29d 17h left, until Jan 25 07:50 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 20h<br>20h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (0)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 19h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (5)

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate calls: announce the fixer commit, report send figures, and treat a vet crash as no verdict**<br>• The cold fixer of gate test commits on the caller branch, which neither the spawn prompt nor the gate help says | [`gate-fixer-commit-unannounced`](design-gate-fixer-commit-unannounced.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | gate, farm, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Gate refuses a run session's tier 3 call that names one test**<br>• Let a run session make a tier 3 call whose filter names exactly one fully qualified test | [`run-one-named-tier3-test`](design-run-one-named-tier3-test.md) | darn · solid | T4 |  |  | 1h<br>1h | gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver |  |  |  | 20h<br>2h | dobby, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, the Process Lasso rule removed, and checks of what never ran on Windows | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 20h<br>4h | farm |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) |  | 1h<br>1h | farm, gate |

## [P4 One hub supports several languages](project-hub-several-languages.md) (5)

[`hub-several-languages`](design-hub-several-languages.md) · Age 18h · Owner `neve`

Each test tier gets its own language and build, so a change runs only the tests it reaches in each language

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Let a tier name its own scoper and build**<br>• Two new tier keys, and the hub's languages derived from the tiers | [`tier-names-its-language`](design-tier-names-its-language.md) | darn · solid | T8 |  |  | 0m<br>0m | gate, config |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Choose the tests of a change per language**<br>• Each tier derives its own targets, so no tier gets another language's targets | [`gate-scope-per-language`](design-gate-scope-per-language.md) | darn · wide | T5 |  |  | 0m<br>0m | gate |

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Read every language of a hub outside the gate**<br>• Shell guard, session settings, cache trimming, machine setup, lenses and glyphs | [`hub-languages-around-gate`](design-hub-languages-around-gate.md) | darn · solid | T5 |  |  | 0m<br>0m | config, lenses, process |
| T9 | `draft` **Send a farm run in its tier's language**<br>• Toolchains, packages and the bar follow the tier and not the hub | [`farm-run-tier-language`](design-farm-run-tier-language.md) | darn · solid | T5 |  |  | 0m<br>0m | gate, farm |
| T10 | `draft` **Test-first per language, and add a language to a hub**<br>• A fix counts as tested in its own language, and a preset adds tiers beside the first | [`second-language-setup`](design-second-language-setup.md) | darn · solid | T6 |  |  | 0m<br>0m | gate, config, docs |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (0)

[`csharp-runs`](design-csharp-runs.md) · Age 20h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 20h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 20h<br>20h | report |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Give recurring notes a type of their own, chore, with handle letter C**<br>• Show recurring notes apart from ordinary notes, with their period, last filing and next filing | [`chore-note-type`](design-chore-note-type.md) | darn · solid | Darn-Write | neve | `A [1]` | 12m<br>12m | board |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 4h<br>4h | docs |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>3h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 4h<br>4h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-weekly`](design-docs-check-weekly.md) |  | 4h<br>4h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-weekly`](design-open-studies-weekly.md) |  | 4h<br>4h | docs |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | P4 |  | 18h<br>18h | testkit |
