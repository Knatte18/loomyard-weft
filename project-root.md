# P0 Root: entries under no project

Rendered 2026-12-11 10:20 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 2h<br>24m | fabric, loom |
| T14 | **Bug hunt: sessions, mail and the dobby** | [`bug-hunt-sessions`](design-bug-hunt-sessions.md) | darn · research | Darn-Write | neve | `B [2]` | 23m<br>23m | reed, shuttle, creel, dobby |

## Ready (7)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A zombie parent-lock holder reads as live and stalls the queue** | [`parentlock-zombie-holder`](design-parentlock-zombie-holder.md) | darn · light |  | 5 |  | 15m<br>15m | landing, process |
| T3 | **Tender resume reads the adopt hold outside the pause record lock** | [`tender-resume-hold-unlocked`](design-tender-resume-hold-unlocked.md) | darn · light |  | 6 |  | 15m<br>15m | tender |
| T13 | **A torn Seed-Child override record leaves stale run settings** | [`seedchild-override-record-torn`](design-seedchild-override-record-torn.md) | darn · light |  | 7 |  | 15m<br>15m | batten, config |
| T15 | **Bug hunt: the gate and the farm** | [`bug-hunt-gate`](design-bug-hunt-gate.md) | darn · research |  | 1 |  | 23m<br>23m | gate, farm |
| T16 | **A torn circling decision file wedges the review round** | [`circling-decision-torn-wedge`](design-circling-decision-torn-wedge.md) | darn · solid |  | 2 |  | 15m<br>14m | shed, burler, landing, arbiter |
| T18 | **Resuming a killed anchor move discards edits made after the kill** | [`anchor-resume-drops-edits`](design-anchor-resume-drops-edits.md) | darn · solid |  | 3 |  | 14m<br>13m | fabric |
| T19 | **A note slug with / or .. reaches files outside the board directory** | [`board-note-slug-path-escape`](design-board-note-slug-path-escape.md) | darn · solid |  | 4 |  | 14m<br>13m | board |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **A torn arbiter attempt record fails every arbiter read of the run** | [`arbiter-attempt-torn-record`](design-arbiter-attempt-torn-record.md) | darn · solid | T16 |  |  | 15m<br>5m | loom, arbiter |
| T20 | **A loop drops a failed-stop write error and leaves the run running** | [`loop-failed-stop-dropped`](design-loop-failed-stop-dropped.md) | darn · light | T16 |  |  | 15m<br>5m | shed |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) |  | 6m<br>1m | batten, loom |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **Bug hunt: fabric, the board and pushes** | [`bug-hunt-fabric`](design-bug-hunt-fabric.md) |  | 23m<br>23m | fabric, board |
