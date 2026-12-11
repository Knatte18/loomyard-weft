# P0 Root: entries under no project

Rendered 2026-12-11 16:00 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Format every language automatically where a row ends**<br>• ruff format, gofmt, prettier/biome, dotnet format whitespace run by lym before the row gate; formatters only, green carry kept | [`language-format-lint`](design-language-format-lint.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | gate, loom |
| T21 | **Carry the board's post-save render warning in write results** | [`board-raddle-wai-followup-38217f`](design-board-raddle-wai-followup-38217f.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>52m | board |
| T22 | **Reach the farm over outbound SSH alone**<br>• Carry the farm-to-listener connection in an ssh -R forward, for callers that take no inbound connection | [`farm-over-ssh-only`](design-farm-over-ssh-only.md) | darn · solid | starting · Worktree-Create | neve |  | 1h<br>46m | farm, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Hand a run's friction notes on at Land, and close the task window after Run-Shed** | [`friction-handoff-close-window`](design-friction-handoff-close-window.md)<br>[Sketch](decision-friction-handoff-close-window.md) | darn · light | T11 |  |  | 5m<br>5m | batten, friction, cwd, reed, termwindow, docs |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Turn loom's Friction-Reflect row into a stub that reflects nothing** | [`friction-reflect-stub`](design-friction-reflect-stub.md)<br>[Sketch](decision-friction-reflect-stub.md) | darn · light | T6 |  |  | 5m<br>5m | loom, friction, shed, docs |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 1h<br>52m | creel |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Reflect friction notes of several runs in one dobby agent** | [`dobby-friction-reflection`](design-dobby-friction-reflection.md)<br>[Sketch](decision-dobby-friction-reflection.md) | darn · light | T10 |  |  | 5m<br>5m | dobby, friction, loom, cwd, stencil, pattern, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Drop a review escalation forward whose round is settled before the orch acts**<br>• circling accept refuses with not awaiting when the round was accepted first | [`escalation-forward-settled`](design-escalation-forward-settled.md) |  | 40m<br>40m | loom, dobby |
| E3 |  | **Decide whether accepting over a BLOCKING finding stays held at full** | [`autonomy-levels-followup-952e81`](design-autonomy-levels-followup-952e81.md) |  | 23m<br>23m | orch |
| E4 |  | **Release raddle-filed parts once their park lifts** | [`raddle-files-rel-followup-772b50`](design-raddle-files-rel-followup-772b50.md) |  | 22m<br>22m | board, loom, shed |
| E5 |  | **Verify claude auth status renews a token 15 minutes before expiry** | [`tented-token-ren-followup-53dc8a`](design-tented-token-ren-followup-53dc8a.md) |  | 18m<br>13m | shuttle, claude |
