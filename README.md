# Board

Rendered 2026-12-23 19:48 UTC; every age below is as of then.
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
| Re-login | `A [1]` 6d 23h left, until Dec 30 19:48 UTC; `B [2]` 4d 13h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (5)

[`peer-machines`](design-peer-machines.md) · Age 8d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH** | [`peer-join-and-roles`](design-peer-join-and-roles.md)<br>[Sketch](decision-peer-join-and-roles.md) | arras · solid | Weave · Weaver | neve | `A [1]` | 5h<br>5h | farm, gate, creel, process, claude, heddle, docs, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Peer services carry every gate run over one proven connection, and a farm serves with swap on** | [`peer-carried-farm-runs`](design-peer-carried-farm-runs.md)<br>[Sketch](decision-peer-carried-farm-runs.md) | darn · light | T5 |  |  | 5h<br>1h | farm, gate, docs, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **A farm starts and updates its own farm server, and senders stop deploying to it** | [`farm-starts-own-server`](design-farm-starts-own-server.md)<br>[Sketch](decision-farm-starts-own-server.md) | darn · light | T28 |  |  | 5h<br>3h | farm, gate, deploy, docs, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Find opted-in machines on the local network, and relay between two peers of one machine** | [`peer-lan-and-relay`](design-peer-lan-and-relay.md)<br>[Sketch](decision-peer-lan-and-relay.md) | darn · light | T29 |  |  | 5h<br>5h | farm, heddle, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide** | [`farm-hub-one-switch`](design-farm-hub-one-switch.md)<br>[Sketch](decision-farm-hub-one-switch.md) | darn · light | T30 |  |  | 5h<br>5h | gate, farm, config, cwd, docs |

## [P3 Neve and Septim run full auto whenever the operator is away, day or night](project-unattended-nights.md) (1)

`unattended-nights` · Age 6d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop that comes while the operator is away, at any hour

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **One away button per orch that both the auto mode and Slack follow**<br>• While the operator is away an orch at full asks nothing it may settle itself, and Slack carries only knock-offs and answers to the operator; away is set per orch, and lym keeps that orch told across compact, distill and refresh | [`away-for-auto-and-slack`](design-away-for-auto-and-slack.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 1h<br>47m | slack, orch, reed, dobby |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (1)

[`test-cut`](design-test-cut.md) · Age 4d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **tmuxrec: remove the session-ends recording that no test outside the package plays** | [`cut-landing-pr-c-followup-fb9ab2`](design-cut-landing-pr-c-followup-fb9ab2.md) | darn · light | T8 |  |  | 13m<br>1m | testkit |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Actions: a board entry that runs a named script, such as a deploy, once the tasks it waits on have landed**<br>• A kind of its own on the board for scripts named in the hub config: it waits through depends_on, starts by itself, tells the orch how it went, and other entries can wait on it | [`script-entries`](design-script-entries.md) | motif · solid | Discussion-Burler-Review | neve | `A [1]` | 33m<br>31m | landing, dobby, board, batten |
| T7 | **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 2h<br>1h | loom, gate, darn |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Refuse plain git push by a run's agents, since lym pushes their commits with the secret check**<br>• A plain git push by an agent passes no secret check | [`run-agents-push-through-lym`](design-run-agents-push-through-lym.md) | darn · solid | T5 |  |  | 2h<br>2h | process, stencil, fabric |
| T11 | **A run's second stop posts the first stop's question**<br>• After a resume, the post for a new halt at Finalize repeated the question and options of the settled one | [`stop-question-stale`](design-stop-question-stale.md) | darn · light | T7 |  |  | 1m<br>1m | shed, loom |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Judge a review fork by what changed in the target, not by reading its shell commands**<br>• The audit of a fork git commands halts runs over harmless tests in a throwaway repository | [`fork-git-audit-by-result`](design-fork-git-audit-by-result.md) | darn · solid | T10 |  |  | 1h<br>1h | burler, stencil |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 5h<br>5h | profiles, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A repository with no Go package yet fails the finalize gate**<br>• go vet ./... exits 1 when no package exists, so a new Go repository cannot land its first docs task | [`gate-no-go-package`](design-gate-no-go-package.md) | darn · solid | T32<br>T5<br>T28<br>T29<br>T31<br>T7<br>T3 |  |  | 1m<br>1m | gate, landing, profiles |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` `parked` **Finish the comment rewrite pilot: short again with the new points, then long**<br>• **Parked**: Waits for the deploy that installs 4c5459cd0; lift the park and release it right after that deploy (operator, 2026-12-23)<br>• The rest of rewrite-trial with the operator: approve the short and long rounds and the settings for the whole repository<br>• `sampler: code_review false` | [`rewrite-trial-rest`](design-rewrite-trial-rest.md) | sampler |  |  |  | 41m<br>41m |  |
| T6 | `draft` **Measure the local run of the tests a farm skips on two landing gates after installing the change**<br>• Read two landing gates after the install and compare the skipped tests with the figures from before the change | [`farm-skips-run-b-followup-0332a0`](design-farm-skips-run-b-followup-0332a0.md) | darn · research |  |  |  | 1h<br>59m | gate, farm |

### Operator steps (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  |  | 5h<br>1h | farm |
| U2 |  | **Deploy lym so that the new rewrite pilot can start**<br>• Run ./update-plugins.sh from the prime once T8 has landed, then close this note | [`deploy-for-rewrite-pilot`](design-deploy-for-rewrite-pilot.md) | T8 |  | 0m<br>0m | deploy |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1h | codex, shuttle |
