# Board

Rendered 2026-12-15 16:48 UTC; every age below is as of then.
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
| Re-login | `A [1]` 15d 2h left, until Dec 30 19:48 UTC; `B [2]` 12d 16h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (5)

[`peer-machines`](design-peer-machines.md) · Age 1h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Peers approved on both sides: the peer record, offer tokens, hub peer lists and the server's per-peer policy** | [`peer-link-core`](design-peer-link-core.md)<br>[Sketch](decision-peer-link-core.md) | arras · solid | Weave · Weaver | neve | `A [1]` | 1h<br>1h | farm, gate, cwd, process |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Own-user farm server: subordinate ids, a home mask and per-peer directories** | [`peer-own-user-runner`](design-peer-own-user-runner.md)<br>[Sketch](decision-peer-own-user-runner.md) | darn · light | T6 |  |  | 1h<br>1h | farm, cwd |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer** | [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)<br>[Sketch](decision-peer-ssh-entry-link.md) | arras · solid | T7 |  |  | 1h<br>1h | farm, gate, testkit, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Placement across connected peers, and keep-off by language row** | [`peer-placement-keep-off`](design-peer-placement-keep-off.md)<br>[Sketch](decision-peer-placement-keep-off.md) | darn · light | T8 |  |  | 1h<br>1h | farm, gate, process |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | T9 |  |  | 1h<br>1h | farm, cwd, docs, heddle |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | darn · driver | Darn-Write | neve | `B [2]` | 9d<br>5h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (10)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Stop outsider issues at intake, before the board** | [`intake-outsider-before-board`](design-intake-outsider-before-board.md) | darn · light | Darn-Write | neve | `A [1]` | 15m<br>15m | board, dobby |
| T4 | **Orch watcher keeps the old context thresholds after lym config orch changes them** | [`orch-watcher-stale-thresholds`](design-orch-watcher-stale-thresholds.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 24m<br>19m | orch, config, creel |
| T11 | **Retire the login-replaced death cause and the ahead-of-expiry restarts of confined sessions**<br>• Under the login-injecting agent policy no tented session holds its login read-only, so the login-replaced death never fires | [`tent-login-replaced-death-retire`](design-tent-login-replaced-death-retire.md) | darn · light | landing · Finalize | neve | `A [1]` | 56m<br>56m | shuttle, claude, shed |
| T12 | **Format step finds ruff only in the worktree root's .venv, so uv projects in subfolders are never formatted** | [`format-ruff-nested-uv-venv`](design-format-ruff-nested-uv-venv.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 24m<br>19m | gate, lint, profiles |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **A defer reply to a hard orch cycle is dropped without telling the orch**<br>• The orch believes a hard cycle is deferred until it times out | [`orch-refused-defer-silent`](design-orch-refused-defer-silent.md) | darn · light | T4 |  |  | 13m<br>12m |  |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **An EXTERNAL creel inject reaches an orch with no sender stamp and reads as the operator's typing** | [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md) | darn · light | T3<br>T10 |  |  | 2h<br>1h | creel, orch |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A live darn session is read as dead (process-gone), so creel delivers it no mail** | [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md) | darn · light | T3<br>T10<br>T2 |  |  | 2h<br>1h | tender, creel, darn, loom, reed |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 9d<br>8h | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | T3 |  | 2d<br>2d | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Review any remote branch, PR or not, in its own pair and session** | [`review-branch-own-session`](design-review-branch-own-session.md) |  | 2m<br>2m | fabric, reed, shuttle |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **Root-driven beam keeps opening a console window for its own worktree** | [`root-beam-no-console-window`](design-root-beam-no-console-window.md) |  | 24m<br>19m | reed, termwindow, pawl |
