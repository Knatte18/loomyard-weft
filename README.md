# Board

Rendered 2026-12-18 06:49 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **8** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 12d 12h left, until Dec 30 19:48 UTC; `B [2]` 10d 2h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 2d · Owner `neve`

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T15<br>T16<br>T17 |  |  | 1d<br>23h | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 1d<br>1d | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (12)

[`gate-speed`](design-gate-speed.md) · Age 21h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Cut the git calls of loomcli tests through a pure loom core and in-process reads**<br>• Restructure internal/loomcli the way fabricengine was cut: rules into loomcore, reads in process, broad flow tests | [`loomcli-test-restructure`](design-loomcli-test-restructure.md)<br>[Sketch](decision-loomcli-test-restructure.md) | raddle | Raddle-File | neve | `B [2]` | 17h<br>16h | loom, testkit, gate |
| T9 | **Run locally the tests a farm finalize call skipped**<br>• A finalize call on a farm peer leaves out the Landlock, subuid and toolchain tests; the landing runs them on the local machine. | [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md) | darn | Code-Bouncer | neve | `A [1]` | 15h<br>15h | gate, farm |
| T32 | **Cut internal/gatecli test cost in git calls, processes and sleep** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 20h<br>17h | testkit, gate |

### Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Measure gate parallelism on Neve at -p 4, 6 and 8**<br>• Research: does a higher -p and GOMAXPROCS shorten a whole-tree tier2 call on Neve without slowing the agents. | [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md) | darn · research |  | 1 |  | 15h<br>15h | gate |
| T35 | **Cut the import closure every test pulls in through tmuxkit**<br>• 273 of 274 test packages import tmuxkit, so a change to lymdirs, fsx or logger runs the whole tree. | [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md) | darn · solid |  | 2 |  | 15h<br>15h | testkit, gate |
| T37 | **Build pairs into hubforge templates once per test binary**<br>• Fixture git is 52 percent of seven git-heavy packages, most of it a pair built per test; build pairs into shared templates. | [`hubforge-pair-templates`](design-hubforge-pair-templates.md) | motif |  | 3 |  | 15h<br>15h | testkit, fabric, gate |
| T38 | **Read remote URLs and repository config in process**<br>• git config --list and remote get-url are 20 percent of the heavy test packages git processes, and run in production too. | [`git-lookups-in-process`](design-git-lookups-in-process.md) | darn |  | 4 |  | 15h<br>15h | git, gate |
| T39 | **Count I/O, page faults and context switches per test package**<br>• CPU time rises with load; add kernel child counts that hold across machines and loads to costkit. | [`costkit-kernel-counts`](design-costkit-kernel-counts.md) | darn |  | 5 |  | 15h<br>15h | testkit, gate |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore** | [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md)<br>[Sketch](decision-loomcli-core-landing-wiring.md) | darn · light | T10<br>T4 |  |  | 0m<br>0m | loom, landing |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30<br>T32 |  |  | 19h<br>19h | testkit, gate |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | T28<br>T10<br>T4 |  |  | 0m<br>0m | loom, pattern |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Decide on the fixture and git-layer findings of the git call sources study**<br>• Pairs built per test and the git layer lookups carry most of seven heavy packages git calls | [`test-git-call-sources-decisions`](design-test-git-call-sources-decisions.md) |  | 16h<br>16h |  |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (14)

`unattended-nights` · Age 20h · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run machinery runs at every level, and the orch settles a run's stops as one rule** | [`run-machinery-core`](design-run-machinery-core.md)<br>[Sketch](decision-run-machinery-core.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 22h<br>20h | dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs |
| T34 | **The caller pushes a new lym to its farm over SSH, checks it, and swaps back when it fails**<br>• A deploy copies the verified lym to the farm through a login path that runs no lym, starts the server, checks it serves, and restores the previous lym when it does not | [`farm-release-swap-back`](design-farm-release-swap-back.md) | darn · solid | Darn-Write | neve | `B [2]` | 21h<br>15h | farm, deploy, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | T4 |  |  | 22h<br>20h | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T34 |  |  | 1d<br>20h | farm, gate, config |

### Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 1d<br>20h | farm, cwd, docs |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 22h<br>20h | board, dobby, batten, pattern, docs |
| T31 | **Resume a StopFailure usage-limit stall at the limit's reset** | [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md) | darn · solid | T4<br>T8 |  |  | 21h<br>20h | shuttle, claude |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 1d<br>20h | farm, docs, heddle, pattern |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T4<br>T10<br>T24 |  |  | 22h<br>20h | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 1d<br>15h | farm, deploy |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 22h<br>20h | dobby, board, orch, stencil, heddle, pattern, docs |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 23h<br>20h | dobby, orch, tender, hibernate |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 22h<br>20h | dobby, claude |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 21h<br>15h | farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Measure the whole brokered commit step by step** | [`gitshim-faster-c-followup-2ceaf8`](design-gitshim-faster-c-followup-2ceaf8.md) | darn · research | Darn-Write | neve | `B [2]` | 22h<br>22h | git |

## [P0 Root: entries under no project](project-root.md) (24)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Make a self-driven beam root-driven again**<br>• The reverse of lym adopt: stop the beam dobby and orch and hand its tasks to the dobby above. | [`beam-to-root-driven`](design-beam-to-root-driven.md) | darn · solid | Darn-Write | neve | `B [2]` | 19h<br>19h | dobby, orch, cli |
| T21 | **Find why dotnet restore and build fail inside a tent on the C# hub**<br>• Research: name what the tent refuses a dotnet build on cs and the smallest grant that cures it, with no policy change. | [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md) | darn · research | Darn-Write | neve | `B [2]` | 23h<br>16h | dotnet |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **Settle the stencil texts that disagree and guard against new copies** | [`stencil-repeats-settle`](design-stencil-repeats-settle.md) | darn |  | 6 |  | 15h<br>15h | stencil, pattern |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **lym shuttle run has no --skill, so a hand-started session loses every plugin**<br>• With claude.session_scope on, a session started by lym shuttle run preloads no skill, so every plugin is off | [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md) | darn · light | T4 |  |  | 22h<br>22h | shuttle |
| T41 | **Let every stencil include a fragment** | [`stencil-fragment-includes`](design-stencil-fragment-includes.md) | darn | T40 |  |  | 15h<br>15h | stencil |

### Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Raddle filing line claims a parked task when none is** | [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md) | darn · light | T4<br>T10 |  |  | 22h<br>22h | loom |
| T14 | **Let the listing hub orch run lym drift defer on a sandbox hub**<br>• A run session of a listing hub is admitted, tented or not; the orch stays refused | [`drift-defer-parent-only`](design-drift-defer-parent-only.md) | darn | T10 |  |  | 23h<br>17m | drift |
| T30 | **Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent** | [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md) | darn · solid | T15<br>T4<br>T10 |  |  | 22h<br>22h | gate, burler, shed |
| T42 | **State the rules writers and reviewers share once** | [`stencil-shared-review-rules`](design-stencil-shared-review-rules.md) | darn | T41 |  |  | 15h<br>15h | stencil |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **tenter namespaces probe survives a replaced binary** | [`tenting-approved-followup-6eea60`](design-tenting-approved-followup-6eea60.md) | darn · light | T4<br>T8<br>T31 |  |  | 16h<br>16h | shuttle |
| T43 | **State the rules for changing code once** | [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md) | darn | T42 |  |  | 15h<br>15h | stencil, arbiter |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>15h | heddle, docs |

### Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T10<br>T24<br>T25<br>T26 |  |  | 22h<br>22h | board |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T43<br>T26 |  |  | 15h<br>15h | stencil, orch |

### Layer F (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T15<br>T16<br>T17<br>T34 |  |  | 15h<br>15h | farm, cleanup |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T12 |  |  | 22h<br>22h | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T10<br>T24<br>T25<br>T26<br>T18 |  |  | 23h<br>17m | board |

### Layer G (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T4<br>T10<br>T12<br>T27<br>T48 |  |  | 17h<br>0m | loom |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | T15<br>T30<br>T32<br>T6<br>T48<br>T9<br>T33<br>T35<br>T37<br>T38<br>T39<br>T7<br>T1<br>T16<br>T17<br>T34<br>T3 |  |  | 16m<br>0m | gate, parsers, testkit, farm |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T15<br>T30<br>T32<br>T6<br>T48<br>T9<br>T33<br>T35<br>T37<br>T38<br>T39<br>T4<br>T10<br>T12<br>T27<br>T11<br>T23 |  |  | 16m<br>0m | gate, burler, loom |

### Layer I (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T15<br>T30<br>T32<br>T6<br>T48<br>T9<br>T33<br>T35<br>T37<br>T38<br>T39<br>T4<br>T10<br>T12<br>T27<br>T11<br>T23<br>T46 |  |  | 16m<br>0m | gate, loom, webster, shed |
| T47 | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) | darn · light | T30<br>T46 |  |  | 15m<br>13m | process, burler |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | T21 |  | 15h<br>15h |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 11d<br>2d | codex, shuttle |
