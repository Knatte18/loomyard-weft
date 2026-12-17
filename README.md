# Board

Rendered 2026-12-17 11:12 UTC; every age below is as of then.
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
| Re-login | `A [1]` 13d 8h left, until Dec 30 19:48 UTC; `B [2]` 10d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 1d · Owner `neve`

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T14<br>T15<br>T16<br>T17 |  |  | 15h<br>3h | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 1d<br>15h | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (4)

[`gate-speed`](design-gate-speed.md) · Age 2h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Hold each test package to its own speed per machine, so gates cannot grow slow again**<br>• A per-machine baseline per package; a touched package that runs over a factor of it fails the gate | [`gate-package-ratchet`](design-gate-package-ratchet.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>1h | gate, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One tenter confinement per host step**<br>• A host step reuses one tenter confinement for all its git calls, so fabricengine gate time drops below the serial floor | [`host-step-one-confinement`](design-host-step-one-confinement.md) | darn · solid |  | 10 |  | 1h<br>1h | fabric, gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Prune internal/gatecli to within 60 s** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | T14<br>T20 |  |  | 1h<br>57m | testkit, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T14<br>T15<br>T30<br>T20<br>T9<br>T32 |  |  | 10m<br>0m | testkit, gate |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (17)

`unattended-nights` · Age 1h · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts** | [`lymnet-farm-layer`](design-lymnet-farm-layer.md)<br>[Sketch](decision-lymnet-farm-layer.md) | arras · solid | Plan-Burler-Review | neve | `A [1]` | 15h<br>1h | farm, gate, testkit, pattern |

### Ready (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run machinery runs at every level, and the orch settles a run's stops as one rule** | [`run-machinery-core`](design-run-machinery-core.md)<br>[Sketch](decision-run-machinery-core.md) | darn · light |  | 7 |  | 3h<br>1h | dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs |
| T21 | **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  | 3 |  | 3h<br>1h | drift, reconcile, config |
| T33 | **A Windows farm comes back after a reboot with no window open**<br>• The farm setup script registers a startup task that keeps WSL up and re-points the port proxy, in place of the keeper window | [`farm-boot-restart`](design-farm-boot-restart.md) | darn · solid |  | 2 |  | 58m<br>58m | farm, deploy, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | T4<br>T21 |  |  | 3h<br>1h | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |
| T34 | **The caller pushes a new lym to its farm over SSH, checks it, and swaps back when it fails**<br>• A deploy copies the verified lym to the farm through a login path that runs no lym, starts the server, checks it serves, and restores the previous lym when it does not | [`farm-release-swap-back`](design-farm-release-swap-back.md) | darn · solid | T14 |  |  | 2h<br>47m | farm, deploy, docs |

### Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T14<br>T34 |  |  | 15h<br>47m | farm, gate, config |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 3h<br>1h | board, dobby, batten, pattern, docs |
| T31 | **Resume a StopFailure usage-limit stall at the limit's reset** | [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md) | darn · solid | T3<br>T4<br>T8 |  |  | 2h<br>1h | shuttle, claude |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15<br>T33 |  |  | 15h<br>57m | farm, cwd, docs |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T4<br>T10<br>T24 |  |  | 3h<br>1h | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 15h<br>1h | farm, docs, heddle, pattern |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 3h<br>1h | dobby, board, orch, stencil, heddle, pattern, docs |

### Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 16h<br>1h | farm, deploy |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 3h<br>1h | dobby, orch, tender, hibernate |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 3h<br>1h | dobby, claude |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1h<br>1h | farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Measure the whole brokered commit step by step** | [`gitshim-faster-c-followup-2ceaf8`](design-gitshim-faster-c-followup-2ceaf8.md) | darn · research | T3 |  |  | 3h<br>3h | git |

## [P0 Root: entries under no project](project-root.md) (20)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Refuse _lym and .lym at a worktree root that is not the anchor**<br>• The shell guard and a commit guard refuse paths under <root>/_lym and <root>/.lym when the root is not the anchor | [`lym-dir-outside-anchor`](design-lym-dir-outside-anchor.md) | darn · solid | Darn-Write | neve | `A [1]` | 37m<br>35m | cwd, darn, shuttle |

### Ready (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An approved host git policy still refused a tented commit**<br>• On sbone the commit was refused for a missing namespaces layer after the policy was approved | [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md) | darn · light |  | 6 |  | 3h<br>3h | shuttle, git |
| T5 | **Point the review lenses at the shipped test-economy rule instead of restating it** | [`lens-test-rule-pointer`](design-lens-test-rule-pointer.md) | darn · light |  | 9 |  | 1h<br>1h | lenses |
| T22 | **A shortname clash refuses hub-wide writes and names no verb to clear it**<br>• The refusal names the leftover clone but only the operator can remove it | [`dup-shortname-refusal-no-verb`](design-dup-shortname-refusal-no-verb.md) | darn · light |  | 4 |  | 4h<br>3h | creel, fabric |
| T23 | **A stuck tented writer or gate fixer is not recovered by a revive**<br>• A fixer blocked on a draft in its input box and a writer with an unanswered question were not recovered | [`tented-stuck-writer-no-revive`](design-tented-stuck-writer-no-revive.md) | darn · light |  | 5 |  | 4h<br>3h |  |
| T28 | **Intake trusts the operator's other GitHub accounts listed in hub config**<br>• `beam: land_notice on` | [`intake-trusted-logins`](design-intake-trusted-logins.md) | darn · light |  | 8 |  | 3h<br>3h | board, config |
| T35 | **Agents get their output paths from lym, never from memory or a handoff**<br>• A lym loom verb prints the current row output paths; stencils tell agents to ask it before writing and keep paths out of handoffs | [`row-output-paths-from-lym`](design-row-output-paths-from-lym.md) | darn · solid |  | 1 |  | 35m<br>35m | stencil, loom, darn, cli |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T3<br>T4 |  |  | 2h<br>2h | shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 3h<br>3h | loom |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T14<br>T15<br>T4<br>T10 |  |  | 3h<br>3h | gate, burler, shed |

### Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26<br>T28 |  |  | 3h<br>3h | board |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 14h<br>3h | heddle, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 3h<br>3h | dobby, loom |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **dotnet restore and build fail inside a tent on the C# hub**<br>• Tented drift capture and the run gate build both fail; a missing NuGet cache grant is the likely cause, not proven | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) |  | 4h<br>3h |  |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>2d | codex, shuttle |
| E3 |  | **lym drift defer on a sandbox hub is still refused to the listing hub orch**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) |  | 4h<br>3h |  |
| E4 |  | **A task writer cannot set the profile of a task it files**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) |  | 3h<br>3h |  |

### Features (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the third tenter trial on lyt, cs and sbone**<br>• Report docs/research/area-trial-sandboxes-round-3.md: which findings ask for a call before tenting goes on | [`area-trial-sand-a8d11e-decisions`](design-area-trial-sand-a8d11e-decisions.md) |  | 4h<br>1h |  |
| F2 |  | **Decisions from the finalize and webster gate time study**<br>• Placement on Septim, the two-machine split, the Septim coverage gap, Neve parallelism and the tmuxkit closure | [`finalize-webste-bac171-decisions`](design-finalize-webste-bac171-decisions.md) |  | 4h<br>4h |  |
| F3 |  | **Decisions from the study of instructions stated more than once**<br>• Five open calls and six tasks from docs/research/one-instruction-per-job.md | [`one-instruction-178ec6-decisions`](design-one-instruction-178ec6-decisions.md) |  | 3h<br>3h | stencil, orch, heddle, pattern |
