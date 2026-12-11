# P0 Root: entries under no project

Rendered 2026-12-11 13:35 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **A running beam project's body cannot be corrected by anyone** | [`running-project-body-uneditable`](design-running-project-body-uneditable.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>3h | board |
| T30 | **Dag batcher: a card batched before its dependencies, and a code-symbol path failing the estimate** | [`dag-batcher-run-stops`](design-dag-batcher-run-stops.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 2h<br>2h | webster |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) | darn · solid | T2 |  |  | 1h<br>44m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Worktree-Teardown fails on read-only directories in scratch**<br>• Weft removal fails with Permission denied when scratch holds a read-only cache tree; make it writable before removal | [`teardown-readonly-scratch`](design-teardown-readonly-scratch.md) |  | 2h<br>2h | landing, fabric |
| B2 |  | **Farm gate fails on node skips when no node toolchain was carried**<br>• farmPrograms counts node as carried while farmDependencies carries nothing without package-lock.json | [`farm-node-carried-without-lock`](design-farm-node-carried-without-lock.md) |  | 1h<br>1h | farm, gate |
| B3 |  | **Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing**<br>• EndSessionByName and endServerWithoutReedSessionLocked still run kill-server on a failed listing, and EndSessionByName takes no server lock | [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md) |  | 39m<br>6m | reed |
| B4 |  | **Edit-loop notice fires on Code-Burler-Fix runs that go on**<br>• three edit-loop notices in 30 min, all from code-burler-fix, none stuck | [`edit-loop-notice-fires-on-fixers`](design-edit-loop-notice-fires-on-fixers.md) |  | 5m<br>5m | shuttle |

## Enhancements (6)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Report a board write whose post-save render file write fails as saved with a warning** | [`board-note-slug-followup-c3fbd1`](design-board-note-slug-followup-c3fbd1.md) |  |  | 1h<br>1h | board |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  |  | 1h<br>1h | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  |  | 3h<br>3h | batten, loom |
| E6 |  | **Renew a tented session token before it expires**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) | T11 |  | 41m<br>41m | shuttle, claude |
| E10 |  | **Accept a cross-hub reply from the strand a message was forwarded to** | [`creel-cross-hub-followup-213ce0`](design-creel-cross-hub-followup-213ce0.md) |  |  | 1h<br>1h | creel |
| E12 |  | **Renew a tented waiter run login from outside every tent**<br>• a run waited on from inside a tent gets no login renewal | [`tented-renew-host-route`](design-tented-renew-host-route.md) | T11 |  | 10m<br>10m | shuttle, claude |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 1h<br>1h | orch |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **Agents and read-only subagents cd away from the worktree root despite the no-cd rule** | [`subagents-cd-despite-rule`](design-subagents-cd-despite-rule.md) |  | 3h<br>3h | shuttle, stencil |
