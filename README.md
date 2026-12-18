# Board

Rendered 2026-12-18 11:32 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 12d 8h left, until Dec 30 19:48 UTC; `B [2]` 9d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 2d · Owner `neve`

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T15<br>T16<br>T17 |  |  | 1d<br>1d | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 2d<br>1d | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (10)

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **One-repository hubforge templates; fabricengine, pairteardown and landingshed tests on shared templates** | [`hubforge-onerepo-fabric-teardown`](design-hubforge-onerepo-fabric-teardown.md)<br>[Sketch](decision-hubforge-onerepo-fabric-teardown.md) | darn · light | Drift-Recheck | neve | `A [1]` | 36m<br>36m | testkit, fabric, landing, pattern, docs |
| T12 | **Timed gate calls go to the farm, not --host local**<br>• The darn stencils send every timed gate call to the hub machine; send them to the farm when one serves the package | [`timed-calls-on-farm`](design-timed-calls-on-farm.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 13m<br>13m | gate, farm, pattern |
| T28 | **loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore** | [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md)<br>[Sketch](decision-loomcli-core-landing-wiring.md) | darn · light | Darn-Write | neve | `B [2]` | 4h<br>4h | loom, landing |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | T28 |  |  | 4h<br>4h | loom, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30 |  |  | 1d<br>1d | testkit, gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **battencli, beamcli, boardengine and fabriccli tests on shared hubforge templates** | [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md)<br>[Sketch](decision-hubforge-batten-beam-board-fab.md) | darn · light | T10<br>T26 |  |  | 36m<br>36m | batten, workspaces, board, fabric, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restructure the battencli and fabriccli tests after the hub templates** | [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md) | darn · solid | T34 |  |  | 4h<br>36m | batten, fabric, testkit |

### Layer O (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T5<br>T2<br>T56<br>T53<br>T55<br>T4<br>T8<br>T34 |  |  | 2h<br>35m | dobby, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 2h<br>2h | dobby, batten |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide Neve fallback -p after the tier2 parallelism bench** | [`neve-gate-paral-150fed-decisions`](design-neve-gate-paral-150fed-decisions.md) |  | 3h<br>3h |  |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (12)

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | landing · Finalize | neve | `B [2]` | 1d<br>1d | farm, gate, config |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 1d<br>1d | board, dobby, batten, pattern, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 1d<br>1d | farm, cwd, docs |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T24 |  |  | 1d<br>1d | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 1d<br>1d | farm, docs, heddle, pattern |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 1d<br>1d | dobby, board, orch, stencil, heddle, pattern, docs |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 1d<br>20h | farm, deploy |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 1d<br>1d | dobby, orch, tender, hibernate |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T24<br>T25<br>T26<br>T27 |  |  | 1d<br>1d | dobby, claude |

### Layer K (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T3<br>T23<br>T20<br>T32 |  |  | 3h<br>35m | farm, deploy |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1d<br>32m | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Tell hubs about the operator-step user note when it is built** | [`autonomy-two-lev-followup-a5f6b1`](design-autonomy-two-lev-followup-a5f6b1.md) |  | 2h<br>2h | dobby, board |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **tenter namespaces probe survives a replaced binary** | [`tenting-approved-followup-6eea60`](design-tenting-approved-followup-6eea60.md) | darn · light | halted · Darn-Write | neve | `A [1]` | 21h<br>4h | shuttle |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | F2 |  | 20h<br>3h |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Give each tent its own /tmp and scratch home** | [`tent-private-mounts`](design-tent-private-mounts.md) |  | 4h<br>3h | shuttle |

## [P0 Root: entries under no project](project-root.md) (31)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Finalize runs the whole landing gate again on a head it already passed** | [`finalize-gate-reruns-same-head`](design-finalize-gate-reruns-same-head.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>1h | landing, gate |
| T14 | **Let the listing hub orch run lym drift defer on a sandbox hub**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | darn | landing · Finalize | neve | `B [2]` | 1d<br>5h | drift |
| T42 | **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | Darn-Write | neve | `A [1]` | 20h<br>20h | stencil |
| T56 | **The dobby runs in the orch pane scope, is OOM-killed with it, and nobody restarts it**<br>• A dobby started from the orch pane shares its 8 GiB cap with every batten run; at 09:20 the kernel killed it and the queue stood 2h20m. | [`dobby-death-unnoticed`](design-dobby-death-unnoticed.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 53m<br>47m | dobby, orch |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T15 |  |  | 1d<br>1d | gate, burler, shed |
| T43 | **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 20h<br>20h | stencil, arbiter |

### Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T24<br>T25<br>T26 |  |  | 1d<br>1d | board |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>20h | heddle, docs |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 20h<br>20h | stencil, orch |

### Layer D (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | T24<br>T34 |  |  | 4h<br>36m | fabric, batten |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T24<br>T25<br>T26 |  |  | 1d<br>1d | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T24<br>T25<br>T26<br>T18 |  |  | 1d<br>5h | board |
| T51 | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) | darn · solid | T13<br>T25<br>T26<br>T44 |  |  | 3h<br>3h | orch, tender |

### Layer E (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17 |  |  | 20h<br>20h | farm, cleanup |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T27<br>T48 |  |  | 21h<br>4h | loom |
| T33 | **Intake caps a flood of untrusted issues**<br>• Thousands of untrusted GitHub issues would slow every timed intake and fill the agent prompt | [`intake-untrusted-flood`](design-intake-untrusted-flood.md) | darn · light | T36<br>T24<br>T25<br>T26<br>T18 |  |  | 3h<br>3h | board |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T34<br>T7<br>T1<br>T16<br>T17<br>T3 |  |  | 4h<br>36m | gate, parsers, testkit, farm |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T34<br>T27<br>T11<br>T23 |  |  | 4h<br>36m | gate, burler, loom |

### Layer H (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T15<br>T30<br>T6<br>T48<br>T34<br>T27<br>T11<br>T23<br>T46 |  |  | 4h<br>36m | gate, loom, webster, shed |
| T47 | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) | darn · light | T30<br>T46 |  |  | 4h<br>4h | process, burler |

### Layer I (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T30<br>T6<br>T3<br>T34<br>T23<br>T46<br>T45 |  |  | 4h<br>36m | gate, farm |
| T54 | **Burler fork audit fails a run on a push to a bare repository the fork created in the same command** | [`burler-fork-audit-bare-repo-push`](design-burler-fork-audit-bare-repo-push.md) | darn · light | T30<br>T46<br>T47 |  |  | 52m<br>48m | burler, process |

### Layer J (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Package costs differ by host through VCS stamping**<br>• Septim builds stamp VCS info and run git, so lymbin costs 20/12 there against 8/0 on Neve | [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md) | darn · light | T7<br>T1<br>T15<br>T16<br>T17<br>T30<br>T6<br>T3<br>T34<br>T23<br>T46<br>T45<br>T2<br>T20 |  |  | 4h<br>36m | gate, farm, testkit |

### Layer K (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T53 | **Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise** | [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md) | darn · solid | T15<br>T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T30<br>T6<br>T34<br>T23<br>T46<br>T45<br>T28<br>T20<br>T32<br>T9 |  |  | 52m<br>36m | gate, landing, dobby |

### Layer L (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T55 | **A triage line the dobby starts on a live triage strand can go undelivered**<br>• After a beam stop and start, the triage agent idled with an empty line while the dobby counted it running. | [`triage-line-undelivered`](design-triage-line-undelivered.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T53 |  |  | 48m<br>48m | dobby |

### Layer M (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T56<br>T53<br>T55 |  |  | 46m<br>45m | dobby |

### Layer N (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T56<br>T4 |  |  | 39m<br>39m | dobby, batten |

### Layer P (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **Run-watch forwards an escalation the arbiter already settled** | [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md) | darn · light | T13<br>T24<br>T25<br>T26<br>T27<br>T29<br>T43<br>T52<br>T56<br>T53<br>T55<br>T4<br>T8 |  |  | 8m<br>8m | dobby, arbiter |

### Bugs (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Bump tenter to the release with the path-independent namespaces probe** | [`tenter-bump-probe-fix`](design-tenter-bump-probe-fix.md) | `ten:T1` |  | 2m<br>2m | shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Decide how a tented .NET build gets its worker-node pipe and NuGet reads** | [`tenting-dotnet-e100cd-decisions`](design-tenting-dotnet-e100cd-decisions.md) |  | 3h<br>3h |  |
