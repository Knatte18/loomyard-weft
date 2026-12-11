# Board

Rendered 2026-12-11 14:26 UTC; every age below is as of then.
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

## [P1 Node and TypeScript hubs](project-typescript-hubs.md) (2)

`typescript-hubs` · Age 5h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) | darn · speed |  | 1 |  | 6h<br>14m | shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Exercise the Node distribution send to a farm that lacks it** | [`ts-farm-node-too-followup-f07ee1`](design-ts-farm-node-too-followup-f07ee1.md) | darn · driver | T11 |  |  | 2h<br>14m | gate, farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (12)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic** | [`tent-account-dir`](design-tent-account-dir.md)<br>[Sketch](decision-tent-account-dir.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 32m<br>32m | shuttle, claude, reed, gate, cwd |
| T6 | **Ship the starting tenter network section and refuse GitHub writes from a tent** | [`tent-github-writes`](design-tent-github-writes.md)<br>[Sketch](decision-tent-github-writes.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 32m<br>32m | docs, board, landing, loom, git, selfreport, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy** | [`tent-credentials-out`](design-tent-credentials-out.md)<br>[Sketch](decision-tent-credentials-out.md) | darn · solid | T4 |  |  | 32m<br>32m | git, cwd, shuttle, slack |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail** | [`tent-creel-dobby`](design-tent-creel-dobby.md)<br>[Sketch](decision-tent-creel-dobby.md) | darn · light | T5<br>T6<br>T14 |  |  | 32m<br>15m | creel, dobby, slack, shuttle, docs, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state** | [`strand-identity-tent-check`](design-strand-identity-tent-check.md)<br>[Sketch](decision-strand-identity-tent-check.md) | darn · light | T4<br>T5<br>T7<br>T3<br>T10 |  |  | 17m<br>15m | reed, shuttle, cwd |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on** | [`strand-broker-daemon`](design-strand-broker-daemon.md)<br>[Sketch](decision-strand-broker-daemon.md) | arras · solid | T1 |  |  | 17m<br>17m | creel, reed, loom, webster, process, dobby, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Route every reed call a tented lym verb makes through creel's strand broker** | [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md)<br>[Sketch](decision-tented-verbs-via-broker.md) | arras · solid | T8 |  |  | 17m<br>17m | shuttle, creel, loom, webster, shed, arbiter, burler, gate, weaver, batten, reed, orch, docs, pattern |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T7 |  | 4d<br>32m | shed, creel, slack, farm |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Give a tented Codex session a chatgpt trusted route**<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  |  | 10m<br>10m | codex, shuttle |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  |  | 18h<br>18h | config |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  |  | 3h<br>3h | landing, batten |
| E11 |  | **Key a tented session TMPDIR per session and clean it up**<br>• the tented TMPDIR is per worktree and never swept; key it per session with cleanup | [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md) | T4 |  | 1h<br>30m | shuttle |

## [P0 Root: entries under no project](project-root.md) (15)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Raddle tasks take no depends_on, and a render failure after a save warns**<br>• refuse depends_on on raddle tasks; report a post-save render failure as a warning | [`board-raddle-wait-render-warn`](design-board-raddle-wait-render-warn.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 2h<br>15m | board, stencil |
| T3 | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 2h<br>18m | reed |
| T11 | **Farm gate fails on node skips when no node toolchain was carried**<br>• farmPrograms counts node as carried while farmDependencies carries nothing without package-lock.json | [`farm-node-carried-without-lock`](design-farm-node-carried-without-lock.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>15m | farm, gate |
| T12 | **Worktree-Teardown fails on read-only directories in scratch**<br>• Weft removal fails with Permission denied when scratch holds a read-only cache tree; make it writable before removal | [`teardown-readonly-scratch`](design-teardown-readonly-scratch.md) | darn · speed | landing · Finalize | neve | `A [1]` | 3h<br>15m | landing, fabric |
| T14 | **Accept a cross-hub reply from the strand a message was forwarded to** | [`creel-cross-hub-followup-213ce0`](design-creel-cross-hub-followup-213ce0.md) | darn · solid | starting · Worktree-Create | neve |  | 1h<br>15m | creel |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Send tier1 and above to the farm whenever it has a free slot**<br>• Under gate_host auto, a free farm slot takes tier1+ runs; this machine is the reserve | [`gate-farm-first`](design-gate-farm-first.md) | darn · light |  | 2 |  | 0m<br>0m | gate, farm |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing**<br>• EndSessionByName and endServerWithoutReedSessionLocked still run kill-server on a failed listing, and EndSessionByName takes no server lock | [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md) | darn · light | T3 |  |  | 1h<br>15m | reed |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

### Enhancements (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  | 2h<br>14m | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 4h<br>4h | batten, loom |
| E6 |  | **Renew a tented session token before it expires**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) |  | 1h<br>1h | shuttle, claude |
| E7 |  | **Judge farm-carried programs from provisioned toolchains** | [`farm-node-carrie-followup-8a4e8d`](design-farm-node-carrie-followup-8a4e8d.md) |  | 2m<br>2m | farm, gate |
| E12 |  | **Renew a tented waiter run login from outside every tent**<br>• a run waited on from inside a tent gets no login renewal | [`tented-renew-host-route`](design-tented-renew-host-route.md) |  | 1h<br>1h | shuttle, claude |
| E13 |  | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) |  | 46m<br>46m | webster |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 2h<br>2h | orch |
