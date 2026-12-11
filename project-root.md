# P0 Root: entries under no project

Rendered 2026-12-11 11:01 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A zombie parent-lock holder reads as live and stalls the queue** | [`parentlock-zombie-holder`](design-parentlock-zombie-holder.md) | darn · light | Darn-Write | neve | `A [1]` | 57m<br>57m | landing, process |
| T3 | **Tender resume reads the adopt hold outside the pause record lock** | [`tender-resume-hold-unlocked`](design-tender-resume-hold-unlocked.md) | darn · light | starting · Worktree-Create | neve |  | 57m<br>57m | tender |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | landing · Finalize | neve | `A [1]` | 3h<br>1h | fabric, loom |
| T16 | **A torn circling decision file wedges the review round** | [`circling-decision-torn-wedge`](design-circling-decision-torn-wedge.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 57m<br>56m | shed, burler, landing, arbiter |
| T18 | **Resuming a killed anchor move discards edits made after the kill** | [`anchor-resume-drops-edits`](design-anchor-resume-drops-edits.md) | darn · solid | Darn-Write | neve | `A [1]` | 56m<br>54m | fabric |
| T19 | **A note slug with / or .. reaches files outside the board directory** | [`board-note-slug-path-escape`](design-board-note-slug-path-escape.md) | darn · solid | Darn-Write | neve | `B [2]` | 56m<br>54m | board |

## Ready (15)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **A failed board-tidy notice aborts every dobby tick until an orch appears** | [`dobby-tidy-notice-stalls-tick`](design-dobby-tidy-notice-stalls-tick.md) | darn · solid |  | 2 |  | 40m<br>39m | dobby, landing |
| T9 | **Agents and read-only subagents cd away from the worktree root despite the no-cd rule** | [`subagents-cd-despite-rule`](design-subagents-cd-despite-rule.md) | darn · light |  | 13 |  | 36m<br>36m | shuttle, stencil |
| T13 | **A torn Seed-Child override record leaves stale run settings** | [`seedchild-override-record-torn`](design-seedchild-override-record-torn.md) | darn · light |  | 1 |  | 57m<br>57m | batten, config |
| T14 | **An inherited gate slot is accepted whoever now holds it, so a gate call can run outside the pool** | [`gate-slot-inherit-any-holder`](design-gate-slot-inherit-any-holder.md) | darn · solid |  | 4 |  | 28m<br>27m | gate, process |
| T15 | **Weaver stops again on a step only the parent can take: reset, needs-parent re-entry, intended drift** | [`weaver-stops-after-parent-step`](design-weaver-stops-after-parent-step.md) | darn · solid |  | 6 |  | 36m<br>11m | weaver, loom, stencil, drift |
| T21 | **Creel daemon: a wrong-strand reply, a torn journal line and machine dedup by id** | [`creel-cross-hub-reply-sender`](design-creel-cross-hub-reply-sender.md) | darn · solid |  | 3 |  | 40m<br>18m | creel |
| T22 | **A failed farm checkout deletes the tree store a granted sibling run was told it holds** | [`farm-tree-store-wipe-sibling`](design-farm-tree-store-wipe-sibling.md) | darn · solid |  | 5 |  | 28m<br>27m | farm |
| T23 | **Whole-record run.json saves revert a stop, a set-aside and usage waits written by other processes** | [`shuttle-run-record-stale-save`](design-shuttle-run-record-stale-save.md) | darn · light |  | 7 |  | 40m<br>40m | shuttle |
| T24 | **reed Down kills the hub-shared tmux server on an unlocked empty check** | [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md) | darn · light |  | 8 |  | 40m<br>40m | reed |
| T25 | **One autonomy mail that fails to forward blocks the mailbox and lets the module go stale** | [`autonomy-mailbox-head-blocks`](design-autonomy-mailbox-head-blocks.md) | darn · light |  | 9 |  | 40m<br>40m | orch, dobby |
| T26 | **The orch watcher loses a usage limit when the tick that read it fails to save** | [`orch-usage-limit-lost-on-save`](design-orch-usage-limit-lost-on-save.md) | darn · light |  | 10 |  | 40m<br>40m | orch |
| T27 | **One failed status or events read kills a working cold fixer and spends an attempt** | [`gatefixer-await-error-kills`](design-gatefixer-await-error-kills.md) | darn · light |  | 11 |  | 28m<br>28m | gate |
| T28 | **A drift capture waiting for a gate slot reads as idle, so its step can be killed** | [`drift-active-skips-slot-wait`](design-drift-active-skips-slot-wait.md) | darn · light |  | 12 |  | 28m<br>28m | drift |
| T29 | **A running beam project's body cannot be corrected by anyone** | [`running-project-body-uneditable`](design-running-project-body-uneditable.md) | darn · light |  | 14 |  | 36m<br>36m | board |
| T30 | **Dag batcher: a card batched before its dependencies, and a code-symbol path failing the estimate** | [`dag-batcher-run-stops`](design-dag-batcher-run-stops.md) | darn · light |  | 15 |  | 12m<br>10m | webster |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **lym beam ready, describe and merge-parent act on a beam another machine owns** | [`beam-ready-skips-owner-check`](design-beam-ready-skips-owner-check.md) | darn · solid | T6 |  |  | 40m<br>17m | landing, cli |
| T17 | **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid | T16 |  |  | 57m<br>47m | loom, arbiter |
| T20 | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) | darn · light | T16 |  |  | 57m<br>46m | shed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 47m<br>37m | batten, loom |
