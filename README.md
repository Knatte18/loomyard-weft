# Board

Rendered 2026-12-17 07:20 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **3** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 13d 12h left, until Dec 30 19:48 UTC; `B [2]` 11d 2h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (8)

[`peer-machines`](design-peer-machines.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **The lymnet module: its base counterparts, test harness and gate, with the network-layer packages moved in** | [`lymnet-module-base`](design-lymnet-module-base.md)<br>[Sketch](decision-lymnet-module-base.md) | arras · solid | Plan-Burler-Fix | neve | `A [1]` | 11h<br>11h | farm, gate, testkit, deploy, pattern, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts** | [`lymnet-farm-layer`](design-lymnet-farm-layer.md)<br>[Sketch](decision-lymnet-farm-layer.md) | arras · solid | T11 |  |  | 11h<br>11h | farm, gate, testkit, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T14 |  |  | 11h<br>11h | farm, gate, config |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 11h<br>11h | farm, cwd, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 11h<br>11h | farm, docs, heddle, pattern |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 12h<br>10h | farm, deploy |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T10<br>T11<br>T14<br>T15<br>T16<br>T17 |  |  | 12h<br>4m | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 23h<br>11h | farm, gate |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Third tenter trial on the sandbox hubs lyt, cs and sbone**<br>• Recheck daily use and cost on lyt, and run steps 1 to 5 on cs and sbone, before loomyard turns tenting on | [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md) | darn · driver | Code-Burler-Review | neve | `A [1]` | 13h<br>13h | shuttle |
| T10 | **lym sandbox from a tent: the sandbox broker request, placement and docs** | [`sandbox-verb-broker`](design-sandbox-verb-broker.md)<br>[Sketch](decision-sandbox-verb-broker.md) | darn · solid | Drift-Recheck | neve | `A [1]` | 11h<br>11h | creel, drift, shuttle, pattern, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make a commit through the git shim fast**<br>• Cut the brokered commit from about 200 ms while keeping it synchronous | [`gitshim-faster-commit`](design-gitshim-faster-commit.md) | darn · solid | T3 |  |  | 13h<br>12h | git |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Run agents on the git shim without the rest of tenting**<br>• A shim state of shuttle.tenting that puts the git shim on PATH with no tenter confinement | [`tenting-shim-only`](design-tenting-shim-only.md) | darn · solid | T3<br>T8 |  |  | 13h<br>12h | shuttle, git |

## [P0 Root: entries under no project](project-root.md) (18)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **One lym-wide rule set for what each entry type becomes, read by every agent that makes tasks** | [`entry-type-rule-set`](design-entry-type-rule-set.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 10h<br>10h | board, dobby, orch, stencil, heddle |
| T13 | **Held-back push notice during a landing in progress advises resume or rebase** | [`held-back-push-during-landing`](design-held-back-push-during-landing.md) | darn · light | landing · Finalize | neve | `A [1]` | 10h<br>10h | landing, fabric |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md)<br>[Sketch](decision-autonomy-full-module.md) | raddle |  | 1 |  | 12h<br>11m | dobby, orch, arbiter, shed |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 12h<br>12h | drift, shuttle |
| T18 | **Find every instruction lym states more than once, and plan one shared text for each** | [`one-instruction-per-job`](design-one-instruction-per-job.md) | darn · research | T4 |  |  | 10h<br>10h | stencil, orch, heddle, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 12h<br>11h | shuttle, shed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 12h<br>12h | shed |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T18<br>T4<br>T10<br>T11<br>T16<br>T17 |  |  | 10h<br>3m | heddle, docs |

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | `draft` **A tented task cannot commit on a hub whose host git policy is not approved**<br>• Turning shuttle.tenting on accepts the hub; the refusal comes only at the first commit | [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md) | darn · light |  |  |  | 14m<br>0m | shuttle, git |
| T21 | `draft` **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  |  |  | 6m<br>0m | drift, reconcile, config |
| T22 | `draft` **A shortname clash refuses hub-wide writes and names no verb to clear it**<br>• The refusal names the leftover clone but only the operator can remove it | [`dup-shortname-refusal-no-verb`](design-dup-shortname-refusal-no-verb.md) | darn · light |  |  |  | 14m<br>0m | creel, fabric |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **dotnet restore and build fail inside a tent on the C# hub**<br>• Tented drift capture and the run gate build both fail; a missing NuGet cache grant is the likely cause, not proven | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) |  | 14m<br>3m |  |
| B3 |  | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) |  | 14m<br>6m |  |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
| E3 |  | **lym drift defer is refused to every caller but the run orch and the operator shell**<br>• A stale drift config and a slow tented capture needed mail to the sandbox hub orch for one defer | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) |  | 14m<br>3m |  |
| E4 |  | **A task writer cannot set the profile of a task it files**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) |  | 6m<br>6m |  |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the third tenter trial on lyt, cs and sbone**<br>• Report docs/research/area-trial-sandboxes-round-3.md: which findings ask for a call before tenting goes on | [`area-trial-sand-a8d11e-decisions`](design-area-trial-sand-a8d11e-decisions.md) | T3 |  | 14m<br>6m |  |
| F2 |  | **Decisions from the finalize and webster gate time study**<br>• Placement on Septim, the two-machine split, the Septim coverage gap, Neve parallelism and the tmuxkit closure | [`finalize-webste-bac171-decisions`](design-finalize-webste-bac171-decisions.md) |  |  | 13m<br>13m |  |
