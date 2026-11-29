# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-11-29 10:06 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 1d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **The dobby resumes lifted pauses, posts severe halts to Slack, keeps quiet on correct waits and chases unsettled stalls** | [`dobby-pause-lift-resume`](design-dobby-pause-lift-resume.md)<br>[Sketch](decision-dobby-pause-lift-resume.md) | darn · solid | Code-Burler-Review | neve | 1d<br>15h | dobby, tender, batten, slack, creel, shuttle, loom, config |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The arbiter takes budget escalations, and nothing lands a round with an open blocking finding unattended** | [`arbiter-budget-escalations-task`](design-arbiter-budget-escalations-task.md) | darn · solid |  | 8 | 58m<br>0m | arbiter, shed, loom, burler |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The orch role texts gain the unattended level's rules and the glossary names the level** | [`orch-unattended-rules`](design-orch-unattended-rules.md)<br>[Sketch](decision-orch-unattended-rules.md) | darn · docs | T32<br>T5 | 5 | 1d<br>58m | orch, heddle |
