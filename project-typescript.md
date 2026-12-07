# P4 TypeScript support in lym through the language table

Rendered 2026-12-07 18:56 UTC; every age below is as of then.
Under: [Board](README.md).

[`typescript`](design-typescript.md) · Age 6h · Owner `neve`

Groups the entries filed from the Sketch `typescript-support`: counter-kind-registry, glyph-alphabet-neutral, import-closure-node-dist, typescript-scope-row, npm-lock-dependency-kind, typescript-red-first-docs, quarry-typescript-alphabet.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 6h<br>2h | farm, gate, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15 |  |  | 6h<br>6h | gate, loom, stencil, darn, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T15 |  |  | 6h<br>6h | quarry, parsers, gate, docs |
