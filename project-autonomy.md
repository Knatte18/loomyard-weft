# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-05 18:55 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 5h · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The board guard of the triage strand, its record reader and the triage role name** | [`triage-strand-guard`](design-triage-strand-guard.md)<br>[Sketch](decision-triage-strand-guard.md) | darn · solid | landing · Finalize | neve | `B [2]` | 27m<br>27m | board, cwd, reed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The dobby starts, concludes and hands on a cold triage agent at full autonomy** | [`triage-agent-dobby`](design-triage-agent-dobby.md)<br>[Sketch](decision-triage-agent-dobby.md) | darn · light | T5 |  |  | 27m<br>26m | dobby, orch, config, shuttle, stencil, heddle, docs, landing |
