# Board

Rendered 2026-12-26 13:27 UTC; every age below is as of then.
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
| Re-login | `A [1]` 29d left, until Jan 24 13:50 UTC; `B [2]` 29d 18h left, until Jan 25 07:50 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 10d · Owner `neve`

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U3 |  | **Join a laptop outside the tailnet to the farm through Neve**<br>• The relay is deployed and never tried on real machines | [`laptop-join-through-neve`](design-laptop-join-through-neve.md) |  | 19h<br>19h | farm |

## [P2 A project works by itself towards a goal](project-goal-driven-projects.md) (0)

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 18h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (4)

[`unattended-nights`](design-unattended-nights.md) · Age 9d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Let the farm keep a hub's files on disk, by default**<br>• Disk by default, RAM for the hub that asks; one day unused and it goes | [`farm-disk-storage`](design-farm-disk-storage.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 43m<br>43m | farm, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Break runs on purpose in lyt and see what recovers by itself**<br>• Eight faults, one run each: farm gone, sessions and daemons ended, a conflicting parent and a flaky test | [`run-fault-trial`](design-run-fault-trial.md) | darn · driver |  |  |  | 19h<br>1h | dobby, farm |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U4 |  | **On Septim: take the new farm script and gaming mode into use**<br>• A deploy, one run of the new Windows script, the list of games, the Process Lasso rule removed, and checks of what never ran on Windows | [`septim-gaming-mode-setup`](design-septim-gaming-mode-setup.md) |  | 19h<br>2h | farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure farm gates on disk against RAM**<br>• Time and room for whole gates with the farm on disk | [`farm-disk-measure`](design-farm-disk-measure.md) | T1 |  | 43m<br>39m | farm, gate |

## [P5 A run in a C# repository goes from start to landing without help](project-csharp-runs.md) (0)

[`csharp-runs`](design-csharp-runs.md) · Age 19h · Owner `neve`

Real tasks in the sandbox hub cs, then a fix for each fault they show

## [P6 Make the hub view a page the operator uses daily](project-hub-view-daily-use.md) (1)

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 19h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 19h<br>19h | report |

## [P0 Root: entries under no project](project-root.md) (19)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Let Describe read the earlier description it replaces**<br>• The prompt lists no earlier description, so the agent stops to ask for it | [`describe-reads-earlier-text`](design-describe-reads-earlier-text.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | landing, stencil |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 3h<br>2h | docs |

### Bugs (8)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Run halts blocked for a human when the farm can give no verdict**<br>• A run halts for a human when the farm can give no verdict, instead of waiting for the farm and re-running the gate | [`farm-no-verdict-wait`](design-farm-no-verdict-wait.md) |  | 0m<br>0m | gate, farm, loom |
| B2 |  | **Test budget finding stops runs on packages whose tests they did not edit**<br>• A noisy CPU figure on a package with unedited tests can stop a run; b8f664df9 covers only CPU-only rises on a WSL or unknown farm | [`cpu-budget-noise-halts-run`](design-cpu-budget-noise-halts-run.md) |  | 0m<br>0m | gate, farm |
| B3 |  | **gate test's cold fixer commits on the caller's branch unannounced**<br>• The cold fixer of gate test commits on the caller branch, which neither the spawn prompt nor the gate help says | [`gate-fixer-commit-unannounced`](design-gate-fixer-commit-unannounced.md) |  | 0m<br>0m | gate, stencil |
| B4 |  | **Cold fixer reply claims every failure fixed when some were not**<br>• A cold fixer reply claimed every failure fixed when some were not; the gate labels the reply as older than its re-run but does not check the claim | [`cold-fixer-false-all-fixed`](design-cold-fixer-false-all-fixed.md) |  | 0m<br>0m | gate |
| B5 |  | **quarry move refuses a destination under .scratch**<br>• lym quarry move refuses a destination under the .scratch link, so a dropped span goes through a throwaway file in a package | [`quarry-move-scratch-destination`](design-quarry-move-scratch-destination.md) |  | 0m<br>0m | quarry |
| B6 |  | **Tackler cannot judge a stop at a detached chain commit**<br>• The Finalize halt from files a batch gate rewrote is fixed by 54a7eba4d; the tackler still refuses a stop whose HEAD is detached | [`tackler-detached-chain-head`](design-tackler-detached-chain-head.md) |  | 0m<br>0m | landing, shed |
| B7 |  | **Verify-budget halt reason cuts off the finding and carries a stranded second way forward**<br>• A verify-budget halt reason cuts off the finding and carries two ways forward | [`budget-halt-reason-truncated`](design-budget-halt-reason-truncated.md) |  | 0m<br>0m | gate, darn |
| B8 |  | **A Go toolchain crash on a farm machine fails the gate call**<br>• A go vet crash in go/types on a farm machine failed the call; the toolchain-crash check matches only compiler, linker and assembler frames | [`vet-toolchain-crash-unseen`](design-vet-toolchain-crash-unseen.md) |  | 0m<br>0m | gate, farm |

### Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 3h<br>3h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 3h<br>3h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 3h<br>3h | docs |
| E5 |  | **Gate refuses a run session's tier 3 call that names one test**<br>• Let a run session make a tier 3 call whose filter names exactly one fully qualified test | [`run-one-named-tier3-test`](design-run-one-named-tier3-test.md) |  | 0m<br>0m | gate |
| E6 |  | **A task session cannot add or remove a throwaway worktree in the sandbox hub**<br>• A task session cannot add or remove a throwaway worktree in a sandbox hub, and entries do not learn of the limit | [`sandbox-worktree-from-task`](design-sandbox-worktree-from-task.md) |  | 0m<br>0m | fabric, board |
| E7 |  | **No verb reports a gate call's send time or packages sent**<br>• No verb reports the send time and packages sent of a gate call | [`report-gate-send-figures`](design-report-gate-send-figures.md) |  | 0m<br>0m | gate, farm |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 17h<br>17h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 17h<br>17h | gate, config, farm |
