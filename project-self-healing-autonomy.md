# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-11-30 10:04 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 2d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Lym posts settle-operator halts to Slack and chases stalled runs** | [`severe-halt-post-stall-chase`](design-severe-halt-post-stall-chase.md) | darn · solid | Code-Burler-Fix | neve | 21h<br>2h | dobby, slack, orch |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Full autonomy: a periodic dobby check finds stuck runs, takes in issues and triages bugs** | [`full-autonomy-dobby-check`](design-full-autonomy-dobby-check.md) | motif |  |  | 2d<br>0m | dobby, board, orch, creel, arbiter, shed |
