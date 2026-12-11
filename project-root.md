# P0 Root: entries under no project

Rendered 2026-12-11 17:21 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Find where arras and darn runs can save more time**<br>• Research: read timing, cost and fixer reports plus row code, rank the places a run still loses time, file each worthwhile proposal as a note | [`run-time-savings-study`](design-run-time-savings-study.md) | darn · research | Darn-Write | neve | `B [2]` | 15m<br>15m | loom, shed, landing, gate, report |
| T10 | **Turn loom's Friction-Reflect row into a stub that reflects nothing** | [`friction-reflect-stub`](design-friction-reflect-stub.md)<br>[Sketch](decision-friction-reflect-stub.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | loom, friction, shed, docs |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Reflect friction notes of several runs in one dobby agent** | [`dobby-friction-reflection`](design-dobby-friction-reflection.md)<br>[Sketch](decision-dobby-friction-reflection.md) | darn · light | T10 |  |  | 1h<br>1h | dobby, friction, loom, cwd, stencil, pattern, docs |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 2h<br>2h | creel |

## Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Autonomy levels by presence, one overview, and cells the operator can change**<br>• halts for the operator at the machine, full for away with Slack knock-offs that wait; one resolved table with config overrides | [`autonomy-presence-levels`](design-autonomy-presence-levels.md)<br>[Sketch](decision-autonomy-presence-levels.md) |  | 1h<br>2m | orch, slack, loom, heddle, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Drop the stub Friction-Reflect row once no run can stand at it**<br>• the stub row stays only so a status naming it resumes; drop it once no hub holds such a run | [`drop-friction-reflect-row`](design-drop-friction-reflect-row.md) |  | 15m<br>15m | loom, shed, friction |
| E3 |  | **Release raddle-filed drafts when a park lift meets their filing in the board replay** | [`raddle-files-rel-followup-51b9b4`](design-raddle-files-rel-followup-51b9b4.md) |  | 11m<br>11m | board |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **Release raddle-filed parts once their park lifts** | [`raddle-files-rel-followup-772b50`](design-raddle-files-rel-followup-772b50.md) |  | 1h<br>1h | board, loom, shed |
