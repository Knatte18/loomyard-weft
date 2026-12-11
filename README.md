# Board

Rendered 2026-12-11 14:45 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **9** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Node and TypeScript hubs](project-typescript-hubs.md) (1)

`typescript-hubs` · Age 5h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Exercise the Node distribution send to a farm that lacks it** | [`ts-farm-node-too-followup-f07ee1`](design-ts-farm-node-too-followup-f07ee1.md) | darn · driver | landing · Finalize | neve | `A [1]` | 2h<br>33m | gate, farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (13)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic** | [`tent-account-dir`](design-tent-account-dir.md)<br>[Sketch](decision-tent-account-dir.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 51m<br>51m | shuttle, claude, reed, gate, cwd |
| T6 | **Ship the starting tenter network section and refuse GitHub writes from a tent** | [`tent-github-writes`](design-tent-github-writes.md)<br>[Sketch](decision-tent-github-writes.md) | darn · light | landing · Finalize | neve | `A [1]` | 51m<br>51m | docs, board, landing, loom, git, selfreport, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy** | [`tent-credentials-out`](design-tent-credentials-out.md)<br>[Sketch](decision-tent-credentials-out.md) | darn · solid | T4 |  |  | 51m<br>51m | git, cwd, shuttle, slack |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail** | [`tent-creel-dobby`](design-tent-creel-dobby.md)<br>[Sketch](decision-tent-creel-dobby.md) | darn · light | T5<br>T6<br>T14 |  |  | 51m<br>34m | creel, dobby, slack, shuttle, docs, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state** | [`strand-identity-tent-check`](design-strand-identity-tent-check.md)<br>[Sketch](decision-strand-identity-tent-check.md) | darn · light | T4<br>T5<br>T7<br>T10 |  |  | 36m<br>34m | reed, shuttle, cwd |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | T1 |  |  | 36m<br>36m | creel, reed, loom, webster, process, dobby, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 36m<br>36m | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T7 |  | 4d<br>51m | shed, creel, slack, farm |

### Enhancements (5)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Give a tented Codex session a chatgpt trusted route**<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  |  | 29m<br>29m | codex, shuttle |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  |  | 18h<br>18h | config |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  |  | 3h<br>3h | landing, batten |
| E9 |  | **Refuse PR-Review, beam pr verbs and pair teardown GitHub writes inside a tent** | [`tent-github-writ-followup-63b137`](design-tent-github-writ-followup-63b137.md) |  |  | 12m<br>12m | landing, git |
| E11 |  | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | T4 |  | 2h<br>49m | shuttle |

## [P0 Root: entries under no project](project-root.md) (14)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Raddle tasks take no depends_on, and a render failure after a save warns**<br>• refuse depends_on on raddle tasks; report a post-save render failure as a warning | [`board-raddle-wait-render-warn`](design-board-raddle-wait-render-warn.md) | darn · light | landing · Finalize | neve | `A [1]` | 3h<br>34m | board, stencil |
| T13 | **Add gate_host farm-first and show it in the Bolt README Farm row**<br>• New beam.gate_host value farm-first: tier1+ to a free farm slot, this machine as reserve; README shows the setting | [`gate-farm-first`](design-gate-farm-first.md) | darn · light | Darn-Write | neve | `A [1]` | 19m<br>10m | gate, farm, board |
| T14 | **Accept a cross-hub reply from the strand a message was forwarded to** | [`creel-cross-hub-followup-213ce0`](design-creel-cross-hub-followup-213ce0.md) | darn · solid | Describe | neve | `A [1]` | 2h<br>34m | creel |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing**<br>• EndSessionByName and endServerWithoutReedSessionLocked still run kill-server on a failed listing, and EndSessionByName takes no server lock | [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md) | darn · light |  | 1 |  | 1h<br>34m | reed |
| T11 | **Automatic formatting and linting for every language**<br>• Formatter and linter per language (ruff, prettier/eslint, dotnet format, gofmt) run by lym, not hand-written gate config | [`language-format-lint`](design-language-format-lint.md) | motif |  | 2 |  | 10m<br>9m | gate, loom, stencil |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Renew a tented session token before it expires**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) | darn · solid |  |  |  | 1h<br>4m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

### Enhancements (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  | 2h<br>33m | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 4h<br>4h | batten, loom |
| E6 |  | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) |  | 4m<br>4m | creel |
| E7 |  | **Judge farm-carried programs from provisioned toolchains** | [`farm-node-carrie-followup-8a4e8d`](design-farm-node-carrie-followup-8a4e8d.md) |  | 21m<br>21m | farm, gate |
| E8 |  | **Carry the board's post-save render warning in write results** | [`board-raddle-wai-followup-38217f`](design-board-raddle-wai-followup-38217f.md) |  | 13m<br>13m | board |
| E13 |  | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) |  | 1h<br>1h | webster |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 2h<br>2h | orch |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) |  | 2h<br>37m | reed |
