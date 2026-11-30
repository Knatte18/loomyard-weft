# P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack

Rendered 2026-11-30 17:02 UTC; every age below is as of then.
Under: [Board](README.md).

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 2d · Owner `neve`

Groups the entries filed from the Sketch `self-healing-runs`: stop-settlement-table, autonomy-unattended-level, loom-verbs-await-park, stop-halt-count, dobby-pause-lift-resume, driver-settles-stops, arbiter-budget-escalations, severe-halt-slack-post, idle-notice-correct-waits, dobby-stall-chase, orch-unattended-rules.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Arbiter and tackler calls render their prompt before recording the attempt, and a newer stencil board copy hands the run over** | [`arbiter-render-first`](design-arbiter-render-first.md)<br>[Sketch](decision-arbiter-render-first.md) | darn · light | Code-Burler-Review | neve | 20m<br>20m | arbiter, shed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time** | [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md)<br>[Sketch](decision-chase-idle-gate-overrun.md) | darn · light | T3<br>T6<br>T23<br>T24<br>T25 |  | 20m<br>20m | dobby, batten |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section** | [`chase-precedence-ladder`](design-chase-precedence-ladder.md)<br>[Sketch](decision-chase-precedence-ladder.md) | darn · solid | T4<br>T24<br>T25 |  | 20m<br>20m | dobby, orch |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included** | [`chase-arbiter-unsettled-halt`](design-chase-arbiter-unsettled-halt.md)<br>[Sketch](decision-chase-arbiter-unsettled-halt.md) | darn · light | T2<br>T24<br>T25 |  | 20m<br>20m | dobby, shuttle, batten |

## Features (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T5 | 1h<br>20m | dobby, board, orch |
