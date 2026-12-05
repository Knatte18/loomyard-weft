# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-05 17:40 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 4h · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | starting · Worktree-Create | neve |  | 6h<br>4h | dobby, board, orch |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light |  | 1 |  | 5h<br>4h | orch, slack, stencil |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) |  | 5h<br>4h | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |
