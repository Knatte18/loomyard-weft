# P4 TypeScript support in lym through the language table

Rendered 2026-12-07 15:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`typescript`](design-typescript.md) · Age 3h · Owner `neve`

Groups the entries filed from the Sketch `typescript-support`: counter-kind-registry, glyph-alphabet-neutral, import-closure-node-dist, typescript-scope-row, npm-lock-dependency-kind, typescript-red-first-docs, quarry-typescript-alphabet.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The import closure is shared in importimpact, and the node-dist toolchain kind** | [`import-closure-node-dist`](design-import-closure-node-dist.md)<br>[Sketch](decision-import-closure-node-dist.md) | darn · light | landing · Finalize | neve | `B [2]` | 3h<br>3h | gate, farm, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Language-neutral card seeds, the typescript-test-files scope kind and the typescript row** | [`typescript-scope-row`](design-typescript-scope-row.md)<br>[Sketch](decision-typescript-scope-row.md) | darn · light | T13 |  |  | 3h<br>3h | gate, parsers |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | T14<br>T13 |  |  | 3h<br>3h | farm, gate, pattern |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15<br>T13<br>T14 |  |  | 3h<br>3h | gate, loom, stencil, darn, docs |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T13<br>T14<br>T15 |  |  | 3h<br>3h | quarry, parsers, gate, docs |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Make node-dist's bin/npm and bin/npx run on the farm** | [`import-closure-n-followup-2745ef`](design-import-closure-n-followup-2745ef.md) |  | 1m<br>1m | farm |
