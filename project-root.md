# P0 Root: entries under no project

Rendered 2026-12-11 14:21 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Raddle tasks take no depends_on, and a render failure after a save warns**<br>• refuse depends_on on raddle tasks; report a post-save render failure as a warning | [`board-raddle-wait-render-warn`](design-board-raddle-wait-render-warn.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 2h<br>11m | board, stencil |
| T3 | **Reed status bar over two rows**<br>• the bar is crowded; split buttons and fields over two rows | [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 2h<br>14m | reed |
| T11 | **Farm gate fails on node skips when no node toolchain was carried**<br>• farmPrograms counts node as carried while farmDependencies carries nothing without package-lock.json | [`farm-node-carried-without-lock`](design-farm-node-carried-without-lock.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 2h<br>11m | farm, gate |
| T12 | **Worktree-Teardown fails on read-only directories in scratch**<br>• Weft removal fails with Permission denied when scratch holds a read-only cache tree; make it writable before removal | [`teardown-readonly-scratch`](design-teardown-readonly-scratch.md) | darn · speed | Darn-Write | neve | `A [1]` | 3h<br>11m | landing, fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Accept a cross-hub reply from the strand a message was forwarded to** | [`creel-cross-hub-followup-213ce0`](design-creel-cross-hub-followup-213ce0.md) | darn · solid |  | 1 |  | 1h<br>11m | creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing**<br>• EndSessionByName and endServerWithoutReedSessionLocked still run kill-server on a failed listing, and EndSessionByName takes no server lock | [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md) | darn · light | T3 |  |  | 1h<br>11m | reed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

## Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) |  | 2h<br>9m | orch, heddle, docs |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 4h<br>3h | batten, loom |
| E6 |  | **Renew a tented session token before it expires**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) |  | 1h<br>1h | shuttle, claude |
| E12 |  | **Renew a tented waiter run login from outside every tent**<br>• a run waited on from inside a tent gets no login renewal | [`tented-renew-host-route`](design-tented-renew-host-route.md) |  | 57m<br>56m | shuttle, claude |
| E13 |  | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) |  | 42m<br>42m | webster |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy level follows whether the operator is at the machine**<br>• halts while the operator is present, full while away, suggested or switched by lym | [`autonomy-follows-presence`](design-autonomy-follows-presence.md) |  | 2h<br>2h | orch |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **Edit-loop notice fires on Code-Burler-Fix runs that go on**<br>• three edit-loop notices in 30 min, all from code-burler-fix, none stuck | [`edit-loop-notice-fires-on-fixers`](design-edit-loop-notice-fires-on-fixers.md) |  | 51m<br>11m | shuttle |
