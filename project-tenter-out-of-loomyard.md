# P2 Remove tenter from Loomyard

Rendered 2026-12-22 15:38 UTC; every age below is as of then.
Under: [Board](README.md).

[`tenter-out-of-loomyard`](design-tenter-out-of-loomyard.md) · Age 14m · Owner `neve`

Loomyard drops all tenting while the new tenter is built on its own in the hub ten

Removes every trace of tenter and tenting from Loomyard, in steps that can partly run in parallel, on Neve without the farm (operator, 2026-12-22).
The note tenting-removal holds the steps.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Remove the git shim, the strand broker and the requests a tented session sends to the host**<br>• `beam: gate_host local` | [`tent-out-1-exits`](design-tent-out-1-exits.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | shuttle, git, cli, docs |
| T18 | **Remove tenter from lym machine, the restore-bytes measurement, the network document and the tent judge**<br>• `beam: gate_host local` | [`tent-out-2-machine`](design-tent-out-2-machine.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | cli, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **Remove the tent around gates, builds, card verifies, drift, the hardener and the rename checks**<br>• `beam: gate_host local` | [`tent-out-3-code-runs`](design-tent-out-3-code-runs.md) | darn · solid |  | 1 |  | 0m<br>0m | gate, cli, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Remove the tent around LLM sessions and retire shuttle.tenting**<br>• `beam: gate_host local` | [`tent-out-4-sessions`](design-tent-out-4-sessions.md) | darn · solid | T11<br>T19 |  |  | 0m<br>0m | shuttle, cli, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Remove internal/tenting, lym tenter, the host git policy and every check of being inside a tent**<br>• `beam: gate_host local` | [`tent-out-5-rest`](design-tent-out-5-rest.md) | darn · solid | T11<br>T18<br>T19<br>T20<br>T16 |  |  | 0m<br>0m | shuttle, git, cli, docs |
