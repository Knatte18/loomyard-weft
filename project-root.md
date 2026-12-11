# P0 Root: entries under no project

Rendered 2026-12-11 19:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 51m<br>22m | reed |
| T5 | **Realign every Bolt onto a squashed board branch from its last-held tip** | [`bolt-squash-realign`](design-bolt-squash-realign.md)<br>[Sketch](decision-bolt-squash-realign.md) | darn · solid | Describe | neve | `A [1]` | 37m<br>37m | fabric, git |
| T6 | **Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table** | [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md)<br>[Sketch](decision-autonomy-cells-overrides.md) | arras · solid | Plan-Burler-Fix | neve | `B [2]` | 2h<br>2h | orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize gate reruns every time the parent branch moves, docs-only moves included** | [`finalize-gate-reruns-on-move`](design-finalize-gate-reruns-on-move.md) | darn · solid |  | 1 |  | 1h<br>22m | landing, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fold the board branch's history daily from the prime dobby, verified and pushed leased** | [`bolt-squash-daily`](design-bolt-squash-daily.md)<br>[Sketch](decision-bolt-squash-daily.md) | arras · solid | T5<br>T6<br>T8 |  |  | 37m<br>37m | fabric, git, dobby, pattern, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Cap the farm's CPU use on demand while the farm machine is in use** | [`farm-cpu-cap`](design-farm-cpu-cap.md) |  | 9m<br>8m | farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Run Finalize over the whole tree again**<br>• Revert 5199821a0: Finalize gates the whole tree at every landing. | [`finalize-whole-tree-again`](design-finalize-whole-tree-again.md) |  | 1h<br>1h | landing, gate |
