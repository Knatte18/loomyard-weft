# Board

Rendered 2026-12-17 10:14 UTC; every age below is as of then.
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
| Re-login | `A [1]` 13d 9h left, until Dec 30 19:48 UTC; `B [2]` 10d 23h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (3)

[`peer-machines`](design-peer-machines.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **The lymnet module: its base counterparts, test harness and gate, with the network-layer packages moved in** | [`lymnet-module-base`](design-lymnet-module-base.md)<br>[Sketch](decision-lymnet-module-base.md) | arras · solid | landing · Finalize | neve | `A [1]` | 14h<br>14h | farm, gate, testkit, deploy, pattern, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T11<br>T14<br>T15<br>T16<br>T17 |  |  | 14h<br>2h | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 1d<br>14h | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (3)

[`gate-speed`](design-gate-speed.md) · Age 1h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Hold each test package to its own speed per machine, so gates cannot grow slow again**<br>• A per-machine baseline per package; a touched package that runs over a factor of it fails the gate | [`gate-package-ratchet`](design-gate-package-ratchet.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>50m | gate, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One tenter confinement per host step**<br>• A host step reuses one tenter confinement for all its git calls, so fabricengine gate time drops below the serial floor | [`host-step-one-confinement`](design-host-step-one-confinement.md) | darn · solid |  | 7 |  | 41m<br>41m | fabric, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | `draft` **Prune internal/gatecli to within 60 s** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light |  |  |  | 18m<br>18m | testkit, gate |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (18)

`unattended-nights` · Age 18m · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | Darn-Write | neve | `B [2]` | 15h<br>18m | shed |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  | 1 |  | 3h<br>17m | drift, reconcile, config |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run machinery runs at every level, and the orch settles a run's stops as one rule** | [`run-machinery-core`](design-run-machinery-core.md)<br>[Sketch](decision-run-machinery-core.md) | darn · light | T6 |  |  | 2h<br>18m | dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs |
| T14 | **The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts** | [`lymnet-farm-layer`](design-lymnet-farm-layer.md)<br>[Sketch](decision-lymnet-farm-layer.md) | arras · solid | T11 |  |  | 14h<br>18m | farm, gate, testkit, pattern |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | T4<br>T21 |  |  | 2h<br>17m | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T14 |  |  | 14h<br>18m | farm, gate, config |

### Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 14h<br>18m | farm, cwd, docs |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 2h<br>17m | board, dobby, batten, pattern, docs |
| T31 | **Resume a StopFailure usage-limit stall at the limit's reset** | [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md) | darn · solid | T3<br>T4<br>T8 |  |  | 1h<br>17m | shuttle, claude |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 14h<br>18m | farm, docs, heddle, pattern |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T4<br>T10<br>T24 |  |  | 2h<br>17m | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

### Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 15h<br>18m | farm, deploy |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 2h<br>17m | dobby, board, orch, stencil, heddle, pattern, docs |

### Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 2h<br>17m | dobby, orch, tender, hibernate |
| T34 | **A farm swaps back to its previous release when a new one breaks it**<br>• After a swap the farm checks its server serves again, and returns to the kept release when it does not | [`farm-release-swap-back`](design-farm-release-swap-back.md) | darn · solid | T17<br>T7 |  |  | 1h<br>18m | farm |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 2h<br>17m | dobby, claude |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **A Windows farm comes back after a reboot with no window open**<br>• The farm setup script registers a startup task that keeps WSL up and re-points the port proxy, in place of the keeper window | [`farm-boot-restart`](design-farm-boot-restart.md) | darn · solid |  |  |  | 0m<br>0m | farm, deploy, docs |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 58m<br>18m | farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Measure the whole brokered commit step by step** | [`gitshim-faster-c-followup-2ceaf8`](design-gitshim-faster-c-followup-2ceaf8.md) | darn · research | T3 |  |  | 2h<br>2h | git |

## [P0 Root: entries under no project](project-root.md) (18)

Owner `neve`

### Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An approved host git policy still refused a tented commit**<br>• On sbone the commit was refused for a missing namespaces layer after the policy was approved | [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md) | darn · light |  | 4 |  | 2h<br>2h | shuttle, git |
| T5 | **Point the review lenses at the shipped test-economy rule instead of restating it** | [`lens-test-rule-pointer`](design-lens-test-rule-pointer.md) | darn · light |  | 6 |  | 50m<br>49m | lenses |
| T22 | **A shortname clash refuses hub-wide writes and names no verb to clear it**<br>• The refusal names the leftover clone but only the operator can remove it | [`dup-shortname-refusal-no-verb`](design-dup-shortname-refusal-no-verb.md) | darn · light |  | 2 |  | 3h<br>2h | creel, fabric |
| T23 | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) | darn · light |  | 3 |  | 3h<br>2h |  |
| T28 | **Intake trusts the operator's other GitHub accounts listed in hub config**<br>• `beam: land_notice on` | [`intake-trusted-logins`](design-intake-trusted-logins.md) | darn · light |  | 5 |  | 2h<br>2h | board, config |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T3<br>T4 |  |  | 1h<br>1h | shuttle |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 2h<br>2h | loom |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T11<br>T14<br>T15<br>T6<br>T4<br>T10 |  |  | 2h<br>2h | gate, burler, shed |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T11<br>T16<br>T17 |  |  | 13h<br>2h | heddle, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26<br>T28 |  |  | 2h<br>2h | board |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 2h<br>2h | dobby, loom |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **dotnet restore and build fail inside a tent on the C# hub**<br>• Tented drift capture and the run gate build both fail; a missing NuGet cache grant is the likely cause, not proven | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) |  | 3h<br>2h |  |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>2d | codex, shuttle |
| E3 |  | **lym drift defer on a sandbox hub is still refused to the listing hub orch**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) |  | 3h<br>2h |  |
| E4 |  | **A task writer cannot set the profile of a task it files**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) |  | 3h<br>3h |  |

### Features (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the third tenter trial on lyt, cs and sbone**<br>• Report docs/research/area-trial-sandboxes-round-3.md: which findings ask for a call before tenting goes on | [`area-trial-sand-a8d11e-decisions`](design-area-trial-sand-a8d11e-decisions.md) |  | 3h<br>50m |  |
| F2 |  | **Decisions from the finalize and webster gate time study**<br>• Placement on Septim, the two-machine split, the Septim coverage gap, Neve parallelism and the tmuxkit closure | [`finalize-webste-bac171-decisions`](design-finalize-webste-bac171-decisions.md) |  | 3h<br>3h |  |
| F3 |  | **Decisions from the study of instructions stated more than once**<br>• Five open calls and six tasks from docs/research/one-instruction-per-job.md | [`one-instruction-178ec6-decisions`](design-one-instruction-178ec6-decisions.md) |  | 2h<br>2h | stencil, orch, heddle, pattern |
