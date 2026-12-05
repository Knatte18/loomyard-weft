# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-05 13:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 19m · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A tackler hand-back goes to the arbiter before the orch, with a recommended option first** | [`full-tackler-arbiter`](design-full-tackler-arbiter.md)<br>[Sketch](decision-full-tackler-arbiter.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>19m | arbiter, shed, loom, stencil |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **At full lym re-runs once a landing halted on a transient kind** | [`full-landing-rerun`](design-full-landing-rerun.md)<br>[Sketch](decision-full-landing-rerun.md) | darn · light | T9 |  |  | 1h<br>19m | landing, shed |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) | darn · solid | T10<br>T11<br>T16 |  |  | 1h<br>19m | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light | T12 |  |  | 1h<br>19m | orch, slack, stencil |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | T12 |  |  | 2h<br>19m | dobby, board, orch |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **The piecer: a cold agent per run notice or chase at full, and the orch's seating of calls** | [`full-piecer`](design-full-piecer.md)<br>[Sketch](decision-full-piecer.md) | darn · light | T9 |  |  | 1h<br>19m | dobby, orch, stencil, shuttle, docs |
