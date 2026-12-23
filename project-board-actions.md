# P2 Actions: board entries that run a script named in the hub config

Rendered 2026-12-23 21:20 UTC; every age below is as of then.
Under: [Board](README.md).

[`board-actions`](design-board-actions.md) · Age 47m · Owner `neve`

Groups the entries filed from the Sketch `script-entries`: action-entry-kind, action-runner, action-stop-and-report, action-landing-holds.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The board entry kind action, its operator-only script config and its release rules** | [`action-entry-kind`](design-action-entry-kind.md)<br>[Sketch](decision-action-entry-kind.md) | darn · light | starting · Worktree-Create | neve |  | 47m<br>47m | board, config, heddle, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **The dobby starts an action, a detached runner runs its script under the landing locks, and the dobby settles it** | [`action-runner`](design-action-runner.md)<br>[Sketch](decision-action-runner.md) | darn · light | T4 |  |  | 47m<br>47m | dobby, batten, board, process, pattern, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Stop a running action, tell the orch and the operator how it went, and settle a script that replaces lym** | [`action-stop-and-report`](design-action-stop-and-report.md)<br>[Sketch](decision-action-stop-and-report.md) | darn · light | T7 |  |  | 47m<br>47m | dobby, config, stencil, hibernate, docs |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An action holds named tasks before they land, and the docs of actions as a whole** | [`action-landing-holds`](design-action-landing-holds.md)<br>[Sketch](decision-action-landing-holds.md) | darn · light | T8 |  |  | 47m<br>47m | landing, board, batten, loom, config, testkit, pattern, docs |
