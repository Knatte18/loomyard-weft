# P0 Root: entries under no project

Rendered 2026-12-11 19:59 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Delegate the pane scopes and refuse git_check tents without one** | [`pane-scope-delegate`](design-pane-scope-delegate.md) | darn · light | starting · Worktree-Create | neve |  | 8m<br>0m | reed, shuttle |
| T2 | **Finalize gate reruns every time the parent branch moves, docs-only moves included** | [`finalize-gate-reruns-on-move`](design-finalize-gate-reruns-on-move.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 1h<br>32m | landing, gate |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1h<br>32m | reed |
| T6 | **Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table** | [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md)<br>[Sketch](decision-autonomy-cells-overrides.md) | arras · solid | Plan-Write | neve | `A [1]` | 2h<br>2h | orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fold the board branch's history daily from the prime dobby, verified and pushed leased** | [`bolt-squash-daily`](design-bolt-squash-daily.md)<br>[Sketch](decision-bolt-squash-daily.md) | arras · solid | T6<br>T8 |  |  | 47m<br>47m | fabric, git, dobby, pattern, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>4d | codex, claude |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Cap the farm's CPU use on demand while the farm machine is in use** | [`farm-cpu-cap`](design-farm-cpu-cap.md) |  |  | 19m<br>18m | farm, gate |
| E4 |  | **Run lym's host git in a worktree only while tenter has frozen the tented start** | [`git-under-tent-freeze`](design-git-under-tent-freeze.md) | T1 |  | 0m<br>0m | git, shuttle |
