# P0 Root: entries under no project

Rendered 2026-12-11 10:14 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 2h<br>18m | fabric, loom |
| T14 | **Bug hunt: sessions, mail and the dobby** | [`bug-hunt-sessions`](design-bug-hunt-sessions.md) | darn · research | starting · Worktree-Create | neve |  | 18m<br>18m | reed, shuttle, creel, dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Bug hunt: the gate and the farm** | [`bug-hunt-gate`](design-bug-hunt-gate.md) | darn · research |  | 1 |  | 18m<br>18m | gate, farm |

## Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **A zombie parent-lock holder reads as live and stalls the queue** | [`parentlock-zombie-holder`](design-parentlock-zombie-holder.md) | darn · light |  |  |  | 10m<br>10m | landing, process |
| T3 | `draft` **Tender resume reads the adopt hold outside the pause record lock** | [`tender-resume-hold-unlocked`](design-tender-resume-hold-unlocked.md) | darn · light |  |  |  | 10m<br>10m | tender |
| T16 | `draft` **A torn circling decision file wedges the review round** | [`circling-decision-torn-wedge`](design-circling-decision-torn-wedge.md) | darn · solid |  |  |  | 10m<br>9m | shed, burler, landing, arbiter |
| T17 | `draft` **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid |  |  |  | 10m<br>9m | loom, arbiter |
| T18 | `draft` **Resuming a killed anchor move discards edits made after the kill** | [`anchor-resume-drops-edits`](design-anchor-resume-drops-edits.md) | darn · solid |  |  |  | 8m<br>7m | fabric |
| T19 | `draft` **A note slug with / or .. reaches files outside the board directory** | [`board-note-slug-path-escape`](design-board-note-slug-path-escape.md) | darn · solid |  |  |  | 9m<br>7m | board |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B10 |  | **A torn Seed-Child override record leaves stale run settings** | [`seedchild-override-record-torn`](design-seedchild-override-record-torn.md) |  | 10m<br>10m | batten, config |
| B12 |  | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) |  | 10m<br>10m | shed |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Close a run window right after Run-Shed, reflect friction after** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 0m<br>0m | batten, loom |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **Bug hunt: fabric, the board and pushes** | [`bug-hunt-fabric`](design-bug-hunt-fabric.md) |  | 18m<br>18m | fabric, board |
