# Board

Rendered 2026-12-16 13:05 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **3** | **A** | **auto** | `3` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 14d 6h left, until Dec 30 19:48 UTC; `B [2]` 11d 20h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (4)

[`peer-machines`](design-peer-machines.md) · Age 21h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer** | [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)<br>[Sketch](decision-peer-ssh-entry-link.md) | arras · solid | Weave · Weaver | neve | `B [2]` | 21h<br>4h | farm, gate, testkit, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Placement across connected peers, and keep-off by language row** | [`peer-placement-keep-off`](design-peer-placement-keep-off.md)<br>[Sketch](decision-peer-placement-keep-off.md) | darn · light | T8 |  |  | 21h<br>21h | farm, gate, process |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | T9 |  |  | 21h<br>21h | farm, cwd, docs, heddle |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | T10 |  | 5h<br>5h | farm, gate |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (8)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Tenter start check is killed at 30 s on a busy machine, and the error blames the lym binary** | [`tenter-check-timeout`](design-tenter-check-timeout.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | shuttle |
| T7 | **Judge a creel sender tented by its process, not its hub** | [`creel-sender-tented-by-process`](design-creel-sender-tented-by-process.md) | darn · light | starting · Worktree-Create | neve |  | 1h<br>1h | creel |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A tented gate call on a tier subdir ran no test** | [`tented-gate-subdir-no-test`](design-tented-gate-subdir-no-test.md) | darn · light |  | 2 |  | 1h<br>1h | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restart a tenting hub's orch** | [`tented-orch-restart-refused`](design-tented-orch-restart-refused.md) | darn · light | T4 |  |  | 1h<br>1h | orch, shuttle |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Take up a run the hub restart cut** | [`restart-cut-run-not-resumed`](design-restart-cut-run-not-resumed.md) | darn · light | T6 |  |  | 1h<br>12m | dobby, batten |
| T13 | **Stop the bashrc warning in a tent** | [`tent-bashrc-denied`](design-tent-bashrc-denied.md) | darn · light | T2 |  |  | 1h<br>12m | shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) |  | 2d<br>5h | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the second lyt trial** | [`area-trial-lyt-6ae2d1-decisions`](design-area-trial-lyt-6ae2d1-decisions.md) |  | 1h<br>1h |  |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Account ledger and hub account locks deadlock across processes**<br>• A loom step and a dobby take the ledger and accounts locks in opposite order | [`account-ledger-lock-order`](design-account-ledger-lock-order.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | claude, dobby |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Keep a config write off the records push lock** | [`config-write-push-lock-wait`](design-config-write-push-lock-wait.md) | darn · light |  | 1 |  | 1h<br>1h | config |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 19h<br>19h | farm, testkit, gate |
| T6 | **Tear down a halted review's pair once its branch is gone** | [`review-branch-ow-followup-9b92b1`](design-review-branch-ow-followup-9b92b1.md) | darn · light | T5 |  |  | 1h<br>1h | dobby, fabric |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Make fabric cleanup --remote list origin-only weft branches and count squash-merged branches as landed** | [`cleanup-remote-weft-only`](design-cleanup-remote-weft-only.md) | darn · solid | T6 |  |  | 1m<br>0m | fabric |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | `draft` **Format after the gate passes, and remove unused C# imports in the same place** | [`format-after-gate-csharp-imports`](design-format-after-gate-csharp-imports.md) | darn · light | T8<br>T9<br>T1<br>T12 |  |  | 1m<br>0m | gate, dotnet |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Make the code rubric hold comments to scribe** | [`code-rubric-comments-scribe`](design-code-rubric-comments-scribe.md) |  | 18m<br>18m | stencil, burler |
| B2 |  | **Keep the host wait from stalling every run under the remote-refs lock** | [`ls-remote-hang-holds-refs-lock`](design-ls-remote-hang-holds-refs-lock.md) |  | 12m<br>3m | fabric, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
