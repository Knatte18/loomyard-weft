# Board

Rendered 2026-12-18 14:02 UTC; every age below is as of then.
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
| Re-login | `A [1]` 12d 5h left, until Dec 30 19:48 UTC; `B [2]` 9d 19h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 2d · Owner `neve`

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | darn · solid | T7<br>T16<br>T17 |  |  | 1d<br>1d | creel, farm |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T17 |  | 2d<br>1d | farm, gate |

## [P2 Make the gates fast again](project-gate-speed.md) (6)

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 7h<br>7h | loom, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **battencli, beamcli, boardengine and fabriccli tests on shared hubforge templates** | [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md)<br>[Sketch](decision-hubforge-batten-beam-board-fab.md) | darn · light | T26 |  |  | 3h<br>3h | batten, workspaces, board, fabric, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restructure the battencli and fabriccli tests after the hub templates** | [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md) | darn · solid | T34 |  |  | 7h<br>3h | batten, fabric, testkit |

### Layer M (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T52 | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) | darn · solid | T13<br>T26<br>T27<br>T29<br>T5<br>T2<br>T53<br>T55<br>T4<br>T8<br>T34 |  |  | 5h<br>3h | dobby, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 5h<br>5h | dobby, batten |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide Neve fallback -p after the tier2 parallelism bench** | [`neve-gate-paral-150fed-decisions`](design-neve-gate-paral-150fed-decisions.md) |  | 6h<br>6h |  |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (9)

`unattended-nights` · Age 1d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | Weave · Weaver | neve | `A [1]` | 1d<br>1d | farm, cwd, docs |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | Dependency-Await · parked ahead of peer-start-root-steps | neve | `A [1]` | 1d<br>1d | farm, docs, heddle, pattern |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 1d<br>1d | dobby, board, orch, stencil, heddle, pattern, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 1d<br>22h | farm, deploy |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 1d<br>1d | dobby, orch, tender, hibernate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T26<br>T27 |  |  | 1d<br>1d | dobby, claude |

### Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid | T7<br>T1<br>T16<br>T17<br>T3<br>T23<br>T20<br>T32 |  |  | 5h<br>3h | farm, deploy |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 1d<br>3h | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Tell hubs about the operator-step user note when it is built** | [`autonomy-two-lev-followup-a5f6b1`](design-autonomy-two-lev-followup-a5f6b1.md) |  | 4h<br>4h | dobby, board |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Rerun step 3 of the tenter trial on cs and sbone** | [`trial-step3-rerun-cs-sbone`](design-trial-step3-rerun-cs-sbone.md) | F2 |  | 22h<br>5h |  |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Decide how a tented .NET build gets its worker-node pipe and NuGet reads** | [`tenting-dotnet-e100cd-decisions`](design-tenting-dotnet-e100cd-decisions.md) |  | 6h<br>1h |  |

## [P0 Root: entries under no project](project-root.md) (28)

Owner `neve`

### Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **PATTERN.md sits at its headroom line, so every new entry stalls a run**<br>• Two runs on 2026-12-18 each had to ask the orch which PATTERN entries to shorten before adding one | [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md) | darn · light | T17<br>T26<br>T48 |  |  | 23m<br>23m | pattern, lint |
| T18 | **Arras release refusal names a motif upsert the motif rule refuses**<br>• The way forward in checkArrasReleases omits motif_reason, so a bug or enhancement task following it is refused | [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md) | darn · light | T26 |  |  | 1d<br>1d | board |
| T19 | **Content a skill and a stencil both need lives in one shared file, which each loads** | [`skills-only-load-sources`](design-skills-only-load-sources.md) | darn · solid | T16<br>T17 |  |  | 1d<br>22h | heddle, docs |
| T44 | **State the calls on a run once** | [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md) | darn | T26 |  |  | 22h<br>22h | stencil, orch |

### Layer B (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Ending a run held at a writer question hangs** | [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md) | darn · solid | T34 |  |  | 7h<br>3h | fabric, batten |
| T27 | **A raddle approval question reaches the orch twice, once through the answerer** | [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md) | darn · light | T13<br>T26 |  |  | 1d<br>1d | dobby, loom |
| T36 | **Let a run session set the profile of a task it files on a sandbox hub**<br>• Every trial task ran on the default profile, as in both earlier trials | [`trial-writer-task-profile`](design-trial-writer-task-profile.md) | darn | T26<br>T18 |  |  | 1d<br>7h | board |
| T51 | **An operator step an agent asks for reaches the operator**<br>• The answerer told a writer to wait for a tenter approval and nothing reached the operator for 30 minutes | [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md) | darn · solid | T13<br>T26<br>T44 |  |  | 6h<br>6h | orch, tender |

### Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup**<br>• TestAnOwnUserRunnerTakesRunsOverThePeerLink leaves a store owned by sub-uid 100000 under /tmp/lym-<uid> when killed, and every lym cleanup --apply fails on it. | [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md) | darn · solid | T7<br>T1<br>T16<br>T17 |  |  | 22h<br>22h | farm, cleanup |
| T11 | **Count an extensionless card target for its parent directory**<br>• planparser lists an extensionless data file in a card target as a Go package, so the card verify gate fails on it. | [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md) | darn · light | T27<br>T48 |  |  | 1d<br>7h | loom |
| T33 | **Intake caps a flood of untrusted issues**<br>• Thousands of untrusted GitHub issues would slow every timed intake and fill the agent prompt | [`intake-untrusted-flood`](design-intake-untrusted-flood.md) | darn · light | T36<br>T26<br>T18 |  |  | 6h<br>6h | board |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Gate fixes in gatecli: silent nested module under scoper none, extensionless renames, farm-lost test race** | [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md) | darn · solid | T48<br>T34<br>T7<br>T1<br>T16<br>T17<br>T3 |  |  | 7h<br>3h | gate, parsers, testkit, farm |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T46 | **Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round** | [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md) | darn · solid | T48<br>T34<br>T27<br>T11<br>T23 |  |  | 7h<br>3h | gate, burler, loom |

### Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T45 | **Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew** | [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md) | darn · solid | T48<br>T34<br>T27<br>T11<br>T23<br>T46 |  |  | 7h<br>3h | gate, loom, webster, shed |
| T47 | **Fork git guard reads quoted-heredoc data as a git command and fails the review round** | [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md) | darn · light | T46 |  |  | 7h<br>7h | process, burler |

### Layer G (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Gate placement ignores host load and a farm stuck in trim**<br>• A loaded Neve wins a whole-tree run over a farm that waits a few minutes for cache trim | [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md) | darn · solid | T7<br>T1<br>T16<br>T17<br>T3<br>T34<br>T23<br>T46<br>T45 |  |  | 6h<br>3h | gate, farm |
| T54 | **Burler fork audit fails a run on a push to a bare repository the fork created in the same command** | [`burler-fork-audit-bare-repo-push`](design-burler-fork-audit-bare-repo-push.md) | darn · light | T46<br>T47 |  |  | 3h<br>3h | burler, process |

### Layer H (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **A cost-baseline stop at Code-Burler-Fix loops instead of naming the baseline raise**<br>• A Fix verify failing only on a cost baseline reruns review and fix rounds and halts with misleading ways forward | [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md) | darn · solid | T46<br>T45<br>T47<br>T54 |  |  | 1h<br>1h | burler, shed, gate |
| T32 | **Package costs differ by host through VCS stamping**<br>• Septim builds stamp VCS info and run git, so lymbin costs 20/12 there against 8/0 on Neve | [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md) | darn · light | T7<br>T1<br>T16<br>T17<br>T3<br>T34<br>T23<br>T46<br>T45<br>T2<br>T20 |  |  | 6h<br>3h | gate, farm, testkit |

### Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T53 | **Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise** | [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md) | darn · solid | T13<br>T26<br>T27<br>T29<br>T34<br>T23<br>T46<br>T45<br>T20<br>T32 |  |  | 3h<br>2h | gate, landing, dobby, farm |

### Layer J (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed** | [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md) | darn · solid | T7<br>T1<br>T16<br>T17<br>T3<br>T23<br>T46<br>T45<br>T20<br>T32<br>T21<br>T53 |  |  | 2h<br>2h | gate, farm |
| T55 | **A triage line the dobby starts on a live triage strand can go undelivered**<br>• After a beam stop and start, the triage agent idled with an empty line while the dobby counted it running. | [`triage-line-undelivered`](design-triage-line-undelivered.md) | darn · light | T13<br>T26<br>T27<br>T29<br>T53 |  |  | 3h<br>3h | dobby |

### Layer K (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Runs a beam stop ended stay halted under the next dobby**<br>• After lym beam stop and start, eleven runs stood halted with loop-ended-by-lym and a hand-run way forward. | [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md) | darn · light | T13<br>T26<br>T27<br>T29<br>T53<br>T55 |  |  | 3h<br>3h | dobby |

### Layer L (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **The dobby drives its runs in its own process, not one batten process each**<br>• Twenty lym batten run processes at 300 MB each filled the dobby scope; drive runs as goroutines instead. | [`dobby-runs-in-process`](design-dobby-runs-in-process.md) | darn · solid | T4 |  |  | 3h<br>3h | dobby, batten |

### Layer N (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **Run-watch forwards an escalation the arbiter already settled** | [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md) | darn · light | T13<br>T26<br>T27<br>T29<br>T52<br>T53<br>T55<br>T4<br>T8 |  |  | 2h<br>2h | dobby, arbiter |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Chain tasks on the paths they change, not on a shared module label**<br>• Tasks record the paths they change; the sibling notice and the chaining rule compare paths, so tasks in the same module but different packages run in parallel | [`deps-by-touched-paths`](design-deps-by-touched-paths.md) | darn · solid | T26 |  |  | 0m<br>0m | board, stencil |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>3d | codex, shuttle |
| E2 |  | **Settle study decision 2, Weaver OK over unrelated gate failures** | [`stencil-shared-c-followup-992085`](design-stencil-shared-c-followup-992085.md) |  | 1h<br>1h | weaver, stencil |
