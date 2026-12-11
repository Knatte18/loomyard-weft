# Board

Rendered 2026-12-11 12:23 UTC; every age below is as of then.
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

`typescript-hubs` · Age 3h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 4h<br>53m | shuttle |
| E9 |  | **Exercise the Node distribution send to a farm that lacks it** | [`ts-farm-node-too-followup-f07ee1`](design-ts-farm-node-too-followup-f07ee1.md) |  | 20m<br>20m | gate, farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (7)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fill every tenter placeholder, give each session its TMPDIR, and refuse a tent that can write lym's per-user state** | [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>2h | shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Restart a tented session whose Claude token expired, renewing the login outside the tent** | [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md) | darn · solid | T10 |  |  | 2h<br>2h | shuttle, claude |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md)<br>[Sketch](decision-area-network-policy.md) | raddle | T10<br>T11<br>T21<br>T23<br>T24<br>T6 |  |  | 3d<br>2m | shuttle, claude |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route the verbs that need reed's tmux server through a lym daemon outside the tent** | [`tmux-verbs-outside-tent`](design-tmux-verbs-outside-tent.md)<br>[Sketch](decision-tmux-verbs-outside-tent.md) | raddle | T10<br>T11<br>T14<br>T21<br>T23<br>T24<br>T1 |  |  | 2h<br>2m | reed, shuttle, creel |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T1 |  | 4d<br>2m | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 16h<br>16h | config |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  | 1h<br>1h | landing, batten |

## [P0 Root: entries under no project](project-root.md) (25)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A failed board-tidy notice aborts every dobby tick until an orch appears** | [`dobby-tidy-notice-stalls-tick`](design-dobby-tidy-notice-stalls-tick.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>2h | dobby, landing |
| T14 | **An inherited gate slot is accepted whoever now holds it, so a gate call can run outside the pool** | [`gate-slot-inherit-any-holder`](design-gate-slot-inherit-any-holder.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>1h | gate, process |
| T17 | **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid | Friction-Reflect | neve | `A [1]` | 2h<br>2h | loom, arbiter |
| T21 | **Creel daemon: a wrong-strand reply, a torn journal line and machine dedup by id** | [`creel-cross-hub-reply-sender`](design-creel-cross-hub-reply-sender.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>1h | creel |
| T22 | **A failed farm checkout deletes the tree store a granted sibling run was told it holds** | [`farm-tree-store-wipe-sibling`](design-farm-tree-store-wipe-sibling.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>1h | farm |

### Ready (10)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Agents and read-only subagents cd away from the worktree root despite the no-cd rule** | [`subagents-cd-despite-rule`](design-subagents-cd-despite-rule.md) | darn · light |  | 8 |  | 1h<br>1h | shuttle, stencil |
| T15 | **Weaver stops again on a step only the parent can take: reset, needs-parent re-entry, intended drift** | [`weaver-stops-after-parent-step`](design-weaver-stops-after-parent-step.md) | darn · solid |  | 1 |  | 1h<br>1h | weaver, loom, stencil, drift |
| T23 | **Whole-record run.json saves revert a stop, a set-aside and usage waits written by other processes** | [`shuttle-run-record-stale-save`](design-shuttle-run-record-stale-save.md) | darn · light |  | 2 |  | 2h<br>2h | shuttle |
| T24 | **reed Down kills the hub-shared tmux server on an unlocked empty check** | [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md) | darn · light |  | 3 |  | 2h<br>2h | reed |
| T25 | **One autonomy mail that fails to forward blocks the mailbox and lets the module go stale** | [`autonomy-mailbox-head-blocks`](design-autonomy-mailbox-head-blocks.md) | darn · light |  | 4 |  | 2h<br>2h | orch, dobby |
| T26 | **The orch watcher loses a usage limit when the tick that read it fails to save** | [`orch-usage-limit-lost-on-save`](design-orch-usage-limit-lost-on-save.md) | darn · light |  | 5 |  | 2h<br>2h | orch |
| T27 | **One failed status or events read kills a working cold fixer and spends an attempt** | [`gatefixer-await-error-kills`](design-gatefixer-await-error-kills.md) | darn · light |  | 6 |  | 1h<br>1h | gate |
| T28 | **A drift capture waiting for a gate slot reads as idle, so its step can be killed** | [`drift-active-skips-slot-wait`](design-drift-active-skips-slot-wait.md) | darn · light |  | 7 |  | 1h<br>1h | drift |
| T29 | **A running beam project's body cannot be corrected by anyone** | [`running-project-body-uneditable`](design-running-project-body-uneditable.md) | darn · light |  | 9 |  | 1h<br>1h | board |
| T30 | **Dag batcher: a card batched before its dependencies, and a code-symbol path failing the estimate** | [`dag-batcher-run-stops`](design-dag-batcher-run-stops.md) | darn · light |  | 10 |  | 1h<br>1h | webster |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **lym beam ready, describe and merge-parent act on a beam another machine owns** | [`beam-ready-skips-owner-check`](design-beam-ready-skips-owner-check.md) | darn · solid | T6 |  |  | 2h<br>1h | landing, cli |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Worktree-Teardown fails on read-only directories in scratch**<br>• Weft removal fails with Permission denied when scratch holds a read-only cache tree; make it writable before removal | [`teardown-readonly-scratch`](design-teardown-readonly-scratch.md) |  | 1h<br>1h | landing, fabric |
| B2 |  | **Farm gate fails on node skips when no node toolchain was carried**<br>• farmPrograms counts node as carried while farmDependencies carries nothing without package-lock.json | [`farm-node-carried-without-lock`](design-farm-node-carried-without-lock.md) |  | 12m<br>12m | farm, gate |

### Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Report a board write whose post-save render file write fails as saved with a warning** | [`board-note-slug-followup-c3fbd1`](design-board-note-slug-followup-c3fbd1.md) |  | 38m<br>38m | board |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  | 24m<br>23m | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 2h<br>1h | batten, loom |
| E6 |  | **One status-bar button per autonomy level**<br>• off, halts and full as separate buttons in reed instead of one stepping toggle | [`autonomy-buttons-per-level`](design-autonomy-buttons-per-level.md) |  | 21m<br>21m | reed |
| E7 |  | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) |  | 21m<br>21m | reed |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 23m<br>23m | orch |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T20 | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) |  | 2h<br>2h | shed |
