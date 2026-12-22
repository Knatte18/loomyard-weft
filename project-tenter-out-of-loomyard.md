# P2 Remove tenter from Loomyard

Rendered 2026-12-22 19:15 UTC; every age below is as of then.
Under: [Board](README.md).

[`tenter-out-of-loomyard`](design-tenter-out-of-loomyard.md) · Age 3h · Owner `neve`

Loomyard drops all tenting while the new tenter is built on its own in the hub ten

Removes every trace of tenter and tenting from Loomyard, in steps that can partly run in parallel, on Neve without the farm (operator, 2026-12-22).
The note tenting-removal holds the steps.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Remove the tent around LLM sessions and retire shuttle.tenting**<br>• `beam: gate_host local` | [`tent-out-4-sessions`](design-tent-out-4-sessions.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3h<br>3h | shuttle, cli, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | `parked` **Remove internal/tenting, lym tenter, the host git policy and every check of being inside a tent**<br>• **Parked**: operator, 2026-12-22: the hub is paused; starts when the operator lifts the pause<br>• `beam: gate_host local` | [`tent-out-5-rest`](design-tent-out-5-rest.md) | darn · solid | T20 |  |  | 3h<br>2h | shuttle, git, cli, docs |
