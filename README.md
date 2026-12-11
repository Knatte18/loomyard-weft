# Board

Rendered 2026-12-11 15:09 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Node and TypeScript hubs](project-typescript-hubs.md) (0)

`typescript-hubs` · Age 6h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (13)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic** | [`tent-account-dir`](design-tent-account-dir.md)<br>[Sketch](decision-tent-account-dir.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | shuttle, claude, reed, gate, cwd |
| T6 | **Ship the starting tenter network section and refuse GitHub writes from a tent** | [`tent-github-writes`](design-tent-github-writes.md)<br>[Sketch](decision-tent-github-writes.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | docs, board, landing, loom, git, selfreport, stencil |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy** | [`tent-credentials-out`](design-tent-credentials-out.md)<br>[Sketch](decision-tent-credentials-out.md) | darn · solid | T4 |  |  | 1h<br>1h | git, cwd, shuttle, slack |
| T14 | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) | darn · solid | T4<br>T6 |  |  | 19h<br>3m | config |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Refuse PR-Review, beam pr verbs and pair teardown GitHub writes inside a tent** | [`tent-github-writ-followup-63b137`](design-tent-github-writ-followup-63b137.md) | darn · light | T6<br>T5 |  |  | 37m<br>3m | landing, git |
| T7 | **Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail** | [`tent-creel-dobby`](design-tent-creel-dobby.md)<br>[Sketch](decision-tent-creel-dobby.md) | darn · light | T5<br>T6 |  |  | 1h<br>58m | creel, dobby, slack, shuttle, docs, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state** | [`strand-identity-tent-check`](design-strand-identity-tent-check.md)<br>[Sketch](decision-strand-identity-tent-check.md) | darn · light | T4<br>T5<br>T7<br>T10 |  |  | 1h<br>58m | reed, shuttle, cwd |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | darn · light | T4<br>T1 |  |  | 2h<br>3m | shuttle |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | T1 |  |  | 1h<br>1h | creel, reed, loom, webster, process, dobby, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 1h<br>1h | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T7 |  | 4d<br>1h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 53m<br>53m | codex, shuttle |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  | 4h<br>4h | landing, batten |

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Running (7)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing**<br>• EndSessionByName and endServerWithoutReedSessionLocked still run kill-server on a failed listing, and EndSessionByName takes no server lock | [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 2h<br>58m | reed |
| T11 | **Format every language automatically where a row ends**<br>• ruff format, gofmt, prettier/biome, dotnet format whitespace run by lym before the row gate; formatters only, green carry kept | [`language-format-lint`](design-language-format-lint.md) | darn · solid | Darn-Write | neve | `A [1]` | 34m<br>20m | gate, loom |
| T12 | **Renew tented tokens ahead of expiry and show time left to re-login**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) | darn · solid | Darn-Write | neve | `A [1]` | 2h<br>19m | shuttle, claude, board |
| T13 | **Add gate_host farm-first and show it in the Bolt README Farm row**<br>• New beam.gate_host value farm-first: tier1+ to a free farm slot, this machine as reserve; README shows the setting | [`gate-farm-first`](design-gate-farm-first.md) | darn · light | landing · Finalize | neve | `B [2]` | 43m<br>35m | gate, farm, board |
| T15 | **Raddle files its tasks released, not as drafts**<br>• Approved raddle proposals put their tasks straight into the queue | [`raddle-files-released`](design-raddle-files-released.md) | darn · light | starting · Open-IDE | neve |  | 1m<br>1m | loom, shed |
| T17 | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) | motif | starting · Worktree-Create | neve |  | 4h<br>1m | batten, loom |
| T20 | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) | darn · solid | starting · Open-Window | neve |  | 1h<br>1h | webster |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) | darn · solid |  | 1 |  | 3h<br>1m | orch, heddle, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Judge farm-carried programs from provisioned toolchains** | [`farm-node-carrie-followup-8a4e8d`](design-farm-node-carrie-followup-8a4e8d.md) | darn · light | T13 |  |  | 46m<br>1m | farm, gate |
| T21 | **Carry the board's post-save render warning in write results** | [`board-raddle-wai-followup-38217f`](design-board-raddle-wai-followup-38217f.md) | darn · solid | T13 |  |  | 37m<br>1m | board |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 28m<br>1m | creel |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E10 |  | **Reach the farm over outbound SSH alone**<br>• Carry the farm-to-listener connection in an ssh -R forward, for callers that take no inbound connection | [`farm-over-ssh-only`](design-farm-over-ssh-only.md) |  | 11m<br>11m | farm, gate |
