# Board

Rendered 2026-12-23 16:49 UTC; every age below is as of then.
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
| Re-login | `A [1]` 7d 2h left, until Dec 30 19:48 UTC; `B [2]` 4d 16h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (5)

[`peer-machines`](design-peer-machines.md) · Age 8d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH** | [`peer-join-and-roles`](design-peer-join-and-roles.md)<br>[Sketch](decision-peer-join-and-roles.md) | arras · solid | Plan-Write | neve | `B [2]` | 2h<br>2h | farm, gate, creel, process, claude, heddle, docs, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Peer services carry every gate run over one proven connection, and a farm serves with swap on** | [`peer-carried-farm-runs`](design-peer-carried-farm-runs.md)<br>[Sketch](decision-peer-carried-farm-runs.md) | darn · light | T5 |  |  | 2h<br>2h | farm, gate, docs, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **A farm starts and updates its own farm server, and senders stop deploying to it** | [`farm-starts-own-server`](design-farm-starts-own-server.md)<br>[Sketch](decision-farm-starts-own-server.md) | darn · light | T28<br>T10 |  |  | 2h<br>20m | farm, gate, deploy, docs, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Find opted-in machines on the local network, and relay between two peers of one machine** | [`peer-lan-and-relay`](design-peer-lan-and-relay.md)<br>[Sketch](decision-peer-lan-and-relay.md) | darn · light | T29 |  |  | 2h<br>2h | farm, heddle, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide** | [`farm-hub-one-switch`](design-farm-hub-one-switch.md)<br>[Sketch](decision-farm-hub-one-switch.md) | darn · light | T30 |  |  | 2h<br>2h | gate, farm, config, cwd, docs |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (1)

`unattended-nights` · Age 6d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Driver liveness record kept fresh during a long tool call** | [`dobby-pass-wave-followup-b9e723`](design-dobby-pass-wave-followup-b9e723.md) | darn · solid | T15 |  |  | 3d<br>1d | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (7)

[`test-cut`](design-test-cut.md) · Age 4d · Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Remove Webster and build every plan with Weaver**<br>• Move the few things Weaver and other code still use out of the webster packages, then delete Webster, its command, config, stencils and tests. | [`remove-webster`](design-remove-webster.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | webster, weaver, loom, shed |
| T18 | **gitrepo: fold the local write, push, fetch and lock tests into their flows** | [`cut-gitrepo-writes-push`](design-cut-gitrepo-writes-push.md)<br>[Sketch](decision-cut-gitrepo-writes-push.md) | darn · light | Code-Bouncer | neve | `A [1]` | 9h<br>1h | git |
| T20 | **fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables** | [`cut-fabriccore-push-merge`](design-cut-fabriccore-push-merge.md)<br>[Sketch](decision-cut-fabriccore-push-merge.md) | darn · light | Darn-Write | neve | `B [2]` | 9h<br>1h | fabric |
| T23 | **fabriccli: gather the hub tests in the add, push and sync flow and delete the rest** | [`cut-fabriccli-flows`](design-cut-fabriccli-flows.md)<br>[Sketch](decision-cut-fabriccli-flows.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 9h<br>1h | fabric |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace** | [`cut-landing-finalize-flow`](design-cut-landing-finalize-flow.md)<br>[Sketch](decision-cut-landing-finalize-flow.md) | darn · light | T1 |  |  | 9h<br>1h | landing |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **landingshed: trim the gate, fixer, batch, queue and parent lock tests** | [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md)<br>[Sketch](decision-cut-landing-gate-queue.md) | darn · light | T25 |  |  | 9h<br>1h | landing |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **landingshed: trim the pull-request, description and config tests and move the notice's key choice** | [`cut-landing-pr-config`](design-cut-landing-pr-config.md)<br>[Sketch](decision-cut-landing-pr-config.md) | darn · light | T26<br>T6 |  |  | 9h<br>0m | landing |

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>1h | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>3d | gate, loom, dotnet |
| T10 | **Run the release gate before a deploy installs anything**<br>• A deploy installs lym first and tests it after, so a red release gate leaves this machine on an unsigned lym that the farm refuses. Test first, then install and sign. | [`deploy-gate-before-install`](design-deploy-gate-before-install.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 20m<br>20m | deploy, gate, farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 3d<br>1d | dobby, fabric |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Refuse the push of a task branch that adds a secret file**<br>• Only planned batches and lym own commits are checked for secret files; darn writers and fixers commit and push unchecked. | [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md) | darn · solid | T9<br>T15<br>T20<br>T23 |  |  | 57m<br>56m | fabric |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T4<br>T9 |  |  | 3d<br>1h | gate, webster |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 2h<br>2h | profiles, docs |

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Retro script: read the transcripts of every account, and fail when it finds none**<br>• The retro script misses sessions under numbered accounts and still exits 0 | [`retro-reads-every-account`](design-retro-reads-every-account.md) | darn · light | T9 |  |  | 0m<br>0m | tools |
| T6 | `draft` **Stop Code-Review from reviewing the change description that Describe writes anew**<br>• Drop the description bullets from the code review rubric, and give Describe the list of changed tests left unrun | [`code-review-skips-description`](design-code-review-skips-description.md) | darn · light | T9<br>T1 |  |  | 0m<br>0m | loom, landing, stencil |
| T7 | `draft` **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | T8 |  |  | 0m<br>0m | loom, gate, darn |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2h<br>2h | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>21h | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the test cut fault study**<br>• Test rows for the gaps the test cut fault study found | [`test-cut-fault-study-decisions`](design-test-cut-fault-study-decisions.md) |  | 1h<br>11m |  |
