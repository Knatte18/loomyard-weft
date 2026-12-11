# P0 Root: entries under no project

Rendered 2026-12-11 19:55 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize gate reruns every time the parent branch moves, docs-only moves included** | [`finalize-gate-reruns-on-move`](design-finalize-gate-reruns-on-move.md) | darn · solid | Darn-Write | neve | `A [1]` | 1h<br>29m | landing, gate |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 58m<br>29m | reed |
| T6 | **Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table** | [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md)<br>[Sketch](decision-autonomy-cells-overrides.md) | arras · solid | Plan-Write | neve | `A [1]` | 2h<br>2h | orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fold the board branch's history daily from the prime dobby, verified and pushed leased** | [`bolt-squash-daily`](design-bolt-squash-daily.md)<br>[Sketch](decision-bolt-squash-daily.md) | arras · solid | T6<br>T8 |  |  | 44m<br>44m | fabric, git, dobby, pattern, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Cap the farm's CPU use on demand while the farm machine is in use** | [`farm-cpu-cap`](design-farm-cpu-cap.md) |  | 16m<br>15m | farm, gate |
| E4 |  | **Delegate the pane scopes and refuse git_check tents without one** | [`pane-scope-delegate`](design-pane-scope-delegate.md) |  | 4m<br>4m | reed, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Realign every Bolt onto a squashed board branch from its last-held tip** | [`bolt-squash-realign`](design-bolt-squash-realign.md)<br>[Sketch](decision-bolt-squash-realign.md) |  | 44m<br>44m | fabric, git |
