# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-12-02 17:00 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **An intake agent started by lym board intake start, issue author trust, and a board guard and outsider mark for the intake strand** | [`intake-agent-guard`](design-intake-agent-guard.md)<br>[Sketch](decision-intake-agent-guard.md) | darn · light | T12<br>T20 |  |  | 0m<br>0m | board, git, shuttle, stencil, orch, cwd |
| T5 | `draft` **Under full autonomy the dobby starts intake on a timer, concludes the intake agent, and lists bug notes to the orch for triage** | [`dobby-intake-triage`](design-dobby-intake-triage.md)<br>[Sketch](decision-dobby-intake-triage.md) | darn · light | T1<br>T7 |  |  | 0m<br>0m | dobby, board, cwd |
| T8 | `draft` **One rolling event record per hub in Bolt, written by every board write and every replay loss** | [`hub-event-record`](design-hub-event-record.md)<br>[Sketch](decision-hub-event-record.md) | darn · solid | T5<br>T28 |  |  | 0m<br>0m | fabric, board, batten, dobby, report, cwd, testkit, pattern |
| T10 | `draft` **Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy** | [`hub-event-writers`](design-hub-event-writers.md)<br>[Sketch](decision-hub-event-writers.md) | darn · light | T8<br>T9 |  |  | 0m<br>0m | config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle |
| T11 | `draft` **lym report digest renders a span of the hub event record as a short summary grouped by entry** | [`hub-event-digest`](design-hub-event-digest.md)<br>[Sketch](decision-hub-event-digest.md) | darn · light | T8 |  |  | 0m<br>0m | report |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Automatic intake and bug triage under full autonomy, and one rolling event record per hub**<br>• Dobby runs intake on a timer, the orch bundles bug notes, and every action and choice lands in order in one hub record | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md)<br>[Sketch](decision-intake-under-full-autonomy.md) |  | 2d<br>46m | dobby, board, orch, report |
