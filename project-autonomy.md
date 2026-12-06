# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-06 14:44 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Full autonomy as a dobby-driven module that acts, spawns cold agents or mails the orch** | [`autonomy-module`](design-autonomy-module.md)<br>[Sketch](decision-autonomy-module.md) | raddle |  | 5 |  | 58m<br>14m | dobby, orch, arbiter, creel |
