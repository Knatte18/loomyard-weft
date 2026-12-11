# P0 Root: entries under no project

Rendered 2026-12-11 16:46 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **gate test: --tier refusal for tier3 and for a package target gives no pointer** | [`gate-tier-refusal-pointer`](design-gate-tier-refusal-pointer.md) | darn · speed | Darn-Write | neve | `B [2]` | 2m<br>2m | gate |
| T5 | **Orch session title is lym's skill-load launch prompt, not the strand name** | [`session-title-strand-name`](design-session-title-strand-name.md) | darn · light | Darn-Write | neve | `B [2]` | 2m<br>2m | shuttle, claude, orch |
| T6 | **Hand a run's friction notes on at Land, and close the task window after Run-Shed** | [`friction-handoff-close-window`](design-friction-handoff-close-window.md)<br>[Sketch](decision-friction-handoff-close-window.md) | darn · light | landing · Finalize | neve | `B [2]` | 51m<br>51m | batten, friction, cwd, reed, termwindow, docs |
| T11 | **Autonomy levels by presence, one overview, and cells the operator can change**<br>• halts for the operator at the machine, full for away with Slack knock-offs that wait; one resolved table with config overrides | [`autonomy-presence-levels`](design-autonomy-presence-levels.md) | motif | Discussion-Burler-Review | neve | `B [2]` | 1h<br>20m | orch, slack, loom, heddle, docs |
| T12 | **Release raddle-filed parts once their park lifts** | [`raddle-files-rel-followup-772b50`](design-raddle-files-rel-followup-772b50.md) | darn · light | starting · Worktree-Create | neve |  | 1h<br>1h | board, loom, shed |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Verify claude auth status renews a token 15 minutes before expiry** | [`tented-token-ren-followup-53dc8a`](design-tented-token-ren-followup-53dc8a.md) | darn · research |  | 1 |  | 1h<br>0m | shuttle, claude |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Turn loom's Friction-Reflect row into a stub that reflects nothing** | [`friction-reflect-stub`](design-friction-reflect-stub.md)<br>[Sketch](decision-friction-reflect-stub.md) | darn · light | T6 |  |  | 51m<br>51m | loom, friction, shed, docs |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 2h<br>1h | creel |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Reflect friction notes of several runs in one dobby agent** | [`dobby-friction-reflection`](design-dobby-friction-reflection.md)<br>[Sketch](decision-dobby-friction-reflection.md) | darn · light | T10 |  |  | 51m<br>51m | dobby, friction, loom, cwd, stencil, pattern, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T22 | **Reach the farm over outbound SSH alone**<br>• Carry the farm-to-listener connection in an ssh -R forward, for callers that take no inbound connection | [`farm-over-ssh-only`](design-farm-over-ssh-only.md) |  | 1h<br>1h | farm, gate |
