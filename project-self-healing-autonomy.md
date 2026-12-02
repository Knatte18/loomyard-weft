# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-12-02 16:51 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Automatic intake and bug triage under full autonomy, and one rolling event record per hub**<br>• Dobby runs intake on a timer, the orch bundles bug notes, and every action and choice lands in order in one hub record | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md)<br>[Sketch](decision-intake-under-full-autonomy.md) | raddle | starting · Worktree-Create | neve |  | 2d<br>36m | dobby, board, orch, report |
