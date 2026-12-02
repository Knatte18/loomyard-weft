# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-12-02 12:34 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) |  | 1d<br>17m | dobby, board, orch |
| F2 |  | **One rolling event record per hub lists every action and choice in order, readable after a night away**<br>• A chronological file of what dobby, the orch and lym verbs did and chose, pruned by age, rendered by lym report digest --since | [`autonomy-digest`](design-autonomy-digest.md) |  | 16m<br>15m | dobby, orch, report |
