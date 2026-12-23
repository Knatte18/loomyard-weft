# P2 Build lym rewrite, the tool that rewrites the comments and docs of a repository

Rendered 2026-12-23 14:53 UTC; every age below is as of then.
Under: [Board](README.md).

`rewrite-tool` · Age 4m · Owner `neve`

Five tasks that build one tool; the rewrite of a repository is a single sampler task of its own, filed later with the tool

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `parked` **lym rewrite: settings, dividing a repository into areas and blocks, the pilot approval, next and lead**<br>• **Parked**: operator, 2026-12-23: far too large and too many tests; the plan is cut down and shown to the operator before anything is built | [`rewrite-divide`](design-rewrite-divide.md)<br>[Sketch](decision-rewrite-divide.md) | arras · light | T3 |  |  | 10m<br>3m | config, stencil, shuttle |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | `parked` **lym rewrite settle: check a worker's block, commit or put it back, and measure it**<br>• **Parked**: operator, 2026-12-23: far too large and too many tests; the plan is cut down and shown to the operator before anything is built | [`rewrite-settle`](design-rewrite-settle.md)<br>[Sketch](decision-rewrite-settle.md) | darn · light | T12<br>T39<br>T13<br>T14 |  |  | 10m<br>3m | fabric, git, shuttle, claude |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | `parked` **Check each rewrite worker's model, effort and skills, and prove that only comments changed**<br>• **Parked**: operator, 2026-12-23: far too large and too many tests; the plan is cut down and shown to the operator before anything is built | [`rewrite-worker-checks`](design-rewrite-worker-checks.md)<br>[Sketch](decision-rewrite-worker-checks.md) | darn · light | T21 |  |  | 10m<br>3m | shuttle, claude, codex, process, stencil |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T35 | `parked` **lym rewrite: spot checks of an area, redo, and taking in the parent's changes**<br>• **Parked**: operator, 2026-12-23: far too large and too many tests; the plan is cut down and shown to the operator before anything is built | [`rewrite-spot-checks`](design-rewrite-spot-checks.md)<br>[Sketch](decision-rewrite-spot-checks.md) | darn · light | T34 |  |  | 10m<br>3m | fabric, stencil |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | `parked` **lym rewrite file and finish: file the task, print the coordinator's spec, restart a lead and close the rewrite**<br>• **Parked**: operator, 2026-12-23: far too large and too many tests; the plan is cut down and shown to the operator before anything is built | [`rewrite-file-finish`](design-rewrite-file-finish.md)<br>[Sketch](decision-rewrite-file-finish.md) | darn · light | T35 |  |  | 10m<br>3m | loom, docs, stencil, pattern, heddle |
