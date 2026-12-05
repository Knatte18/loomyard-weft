# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-05 19:18 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 5h · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The dobby starts, concludes and hands on a cold triage agent at full autonomy** | [`triage-agent-dobby`](design-triage-agent-dobby.md)<br>[Sketch](decision-triage-agent-dobby.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 49m<br>49m | dobby, orch, config, shuttle, stencil, heddle, docs, landing |
