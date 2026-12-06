# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-06 16:04 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Autonomy module core: dispatch, run-post reroute, mail to the orch and reply relay** | [`autonomy-core`](design-autonomy-core.md)<br>[Sketch](decision-autonomy-core.md) | arras · solid | Plan-Burler-Review | neve | `B [2]` | 30m<br>30m | dobby, creel, orch, arbiter, burler, loom, webster, reed, docs, stencil |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Arbiter rulings stay on the run, never as board notes**<br>• A closed-scope ruling is recorded on the run; only its follow-up work reaches the board as a note in the task project | [`arbiter-rulings-off-board`](design-arbiter-rulings-off-board.md) | darn · solid | T4 |  |  | 18m<br>18m | arbiter, loom, shed, board |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | T4<br>T1 |  |  | 30m<br>18m | dobby, arbiter, docs, stencil, orch |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer: a cold agent that answers a run's question at full, and level drops applied per item** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · light | T5 |  |  | 30m<br>30m | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One orch prompt at every level: remove role-autonomy.md, docs, glossary and PATTERN** | [`autonomy-orch-prompt`](design-autonomy-orch-prompt.md)<br>[Sketch](decision-autonomy-orch-prompt.md) | darn · light | T6 |  |  | 30m<br>30m | orch, stencil, dobby, docs, heddle, pattern |
