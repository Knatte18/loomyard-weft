# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-11-30 16:34 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 2d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Full autonomy: a periodic dobby check finds stuck runs, takes in issues and triages bugs** | [`full-autonomy-dobby-check`](design-full-autonomy-dobby-check.md)<br>[Sketch](decision-full-autonomy-dobby-check.md) | raddle | starting · Worktree-Create | neve | 2d<br>3m | dobby, board, orch, creel, arbiter, shed |

## Features (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T1 | 34m<br>34m | dobby, board, orch |
