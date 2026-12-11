# Board

Rendered 2026-12-11 12:04 UTC; every age below is as of then.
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

## [P1 Node and TypeScript hubs](project-typescript-hubs.md) (3)

`typescript-hubs` · Age 2h · Owner `neve`

lym supports hubs whose repository is Node and TypeScript: gate, farm, worktrees, skills and setup.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Run a TypeScript hub's vitest tiers on the farm** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) | darn · driver | landing · Finalize | neve | `B [2]` | 4h<br>34m | gate, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 4h<br>35m | shuttle |
| E9 |  | **Exercise the Node distribution send to a farm that lacks it** | [`ts-farm-node-too-followup-f07ee1`](design-ts-farm-node-too-followup-f07ee1.md) |  | 1m<br>1m | gate, farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (8)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | motif | Discussion-Burler-Fix | neve | `B [2]` | 3d<br>1h | shuttle, claude |
| T8 | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) | darn · solid | landing · Finalize | neve | `B [2]` | 18h<br>2h | shuttle, cli |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fill every tenter placeholder, give each session its TMPDIR, and refuse a tent that can write lym's per-user state** | [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md) | darn · solid | T8 |  |  | 2h<br>2h | shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Restart a tented session whose Claude token expired, renewing the login outside the tent** | [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md) | darn · solid | T10<br>T8 |  |  | 2h<br>2h | shuttle, claude |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route the verbs that need reed's tmux server through a lym daemon outside the tent** | [`tmux-verbs-outside-tent`](design-tmux-verbs-outside-tent.md)<br>[Sketch](decision-tmux-verbs-outside-tent.md) | raddle | T8<br>T10<br>T11<br>T14<br>T21<br>T23<br>T24 |  |  | 2h<br>1h | reed, shuttle, creel |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T4 |  | 4d<br>3h | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 16h<br>16h | config |
| E5 |  | **A hub can make each deploy wait for the operator to approve its diff** | [`deploy-needs-operator-approval`](design-deploy-needs-operator-approval.md) |  | 1h<br>1h | landing, batten |

## [P0 Root: entries under no project](project-root.md) (27)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **A torn Seed-Child override record leaves stale run settings** | [`seedchild-override-record-torn`](design-seedchild-override-record-torn.md) | darn · light | Darn-Write | neve | `B [2]` | 1h<br>1h | batten, config |
| T17 | **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>1h | loom, arbiter |
| T19 | **A note slug with / or .. reaches files outside the board directory** | [`board-note-slug-path-escape`](design-board-note-slug-path-escape.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | board |
| T20 | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) | darn · light | starting · Worktree-Create | neve |  | 1h<br>1h | shed |

### Ready (14)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A failed board-tidy notice aborts every dobby tick until an orch appears** | [`dobby-tidy-notice-stalls-tick`](design-dobby-tidy-notice-stalls-tick.md) | darn · solid |  | 1 |  | 1h<br>1h | dobby, landing |
| T9 | **Agents and read-only subagents cd away from the worktree root despite the no-cd rule** | [`subagents-cd-despite-rule`](design-subagents-cd-despite-rule.md) | darn · light |  | 12 |  | 1h<br>1h | shuttle, stencil |
| T14 | **An inherited gate slot is accepted whoever now holds it, so a gate call can run outside the pool** | [`gate-slot-inherit-any-holder`](design-gate-slot-inherit-any-holder.md) | darn · solid |  | 3 |  | 1h<br>1h | gate, process |
| T15 | **Weaver stops again on a step only the parent can take: reset, needs-parent re-entry, intended drift** | [`weaver-stops-after-parent-step`](design-weaver-stops-after-parent-step.md) | darn · solid |  | 5 |  | 1h<br>1h | weaver, loom, stencil, drift |
| T21 | **Creel daemon: a wrong-strand reply, a torn journal line and machine dedup by id** | [`creel-cross-hub-reply-sender`](design-creel-cross-hub-reply-sender.md) | darn · solid |  | 2 |  | 1h<br>1h | creel |
| T22 | **A failed farm checkout deletes the tree store a granted sibling run was told it holds** | [`farm-tree-store-wipe-sibling`](design-farm-tree-store-wipe-sibling.md) | darn · solid |  | 4 |  | 1h<br>1h | farm |
| T23 | **Whole-record run.json saves revert a stop, a set-aside and usage waits written by other processes** | [`shuttle-run-record-stale-save`](design-shuttle-run-record-stale-save.md) | darn · light |  | 6 |  | 1h<br>1h | shuttle |
| T24 | **reed Down kills the hub-shared tmux server on an unlocked empty check** | [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md) | darn · light |  | 7 |  | 1h<br>1h | reed |
| T25 | **One autonomy mail that fails to forward blocks the mailbox and lets the module go stale** | [`autonomy-mailbox-head-blocks`](design-autonomy-mailbox-head-blocks.md) | darn · light |  | 8 |  | 1h<br>1h | orch, dobby |
| T26 | **The orch watcher loses a usage limit when the tick that read it fails to save** | [`orch-usage-limit-lost-on-save`](design-orch-usage-limit-lost-on-save.md) | darn · light |  | 9 |  | 1h<br>1h | orch |
| T27 | **One failed status or events read kills a working cold fixer and spends an attempt** | [`gatefixer-await-error-kills`](design-gatefixer-await-error-kills.md) | darn · light |  | 10 |  | 1h<br>1h | gate |
| T28 | **A drift capture waiting for a gate slot reads as idle, so its step can be killed** | [`drift-active-skips-slot-wait`](design-drift-active-skips-slot-wait.md) | darn · light |  | 11 |  | 1h<br>1h | drift |
| T29 | **A running beam project's body cannot be corrected by anyone** | [`running-project-body-uneditable`](design-running-project-body-uneditable.md) | darn · light |  | 13 |  | 1h<br>1h | board |
| T30 | **Dag batcher: a card batched before its dependencies, and a code-symbol path failing the estimate** | [`dag-batcher-run-stops`](design-dag-batcher-run-stops.md) | darn · light |  | 14 |  | 1h<br>1h | webster |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **lym beam ready, describe and merge-parent act on a beam another machine owns** | [`beam-ready-skips-owner-check`](design-beam-ready-skips-owner-check.md) | darn · solid | T6 |  |  | 1h<br>1h | landing, cli |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Worktree-Teardown fails on read-only directories in scratch**<br>• Weft removal fails with Permission denied when scratch holds a read-only cache tree; make it writable before removal | [`teardown-readonly-scratch`](design-teardown-readonly-scratch.md) |  | 53m<br>44m | landing, fabric |

### Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Report a board write whose post-save render file write fails as saved with a warning** | [`board-note-slug-followup-c3fbd1`](design-board-note-slug-followup-c3fbd1.md) |  | 19m<br>19m | board |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  | 5m<br>5m | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 1h<br>1h | batten, loom |
| E6 |  | **One status-bar button per autonomy level**<br>• off, halts and full as separate buttons in reed instead of one stepping toggle | [`autonomy-buttons-per-level`](design-autonomy-buttons-per-level.md) |  | 3m<br>3m | reed |
| E7 |  | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) |  | 3m<br>3m | reed |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 4m<br>4m | orch |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T18 | **Resuming a killed anchor move discards edits made after the kill** | [`anchor-resume-drops-edits`](design-anchor-resume-drops-edits.md) |  | 1h<br>1h | fabric |
