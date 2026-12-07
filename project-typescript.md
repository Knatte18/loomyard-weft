# P4 TypeScript support in lym through the language table

Rendered 2026-12-07 12:48 UTC; every age below is as of then.
Under: [Board](README.md).

[`typescript`](design-typescript.md) · Age 38m · Owner `neve`

Groups the entries filed from the Sketch `typescript-support`: counter-kind-registry, glyph-alphabet-neutral, import-closure-node-dist, typescript-scope-row, npm-lock-dependency-kind, typescript-red-first-docs, quarry-typescript-alphabet.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The test counter becomes a declared concern, with the vitest counter, and farm dependency dirs belong to their kind** | [`counter-kind-registry`](design-counter-kind-registry.md)<br>[Sketch](decision-counter-kind-registry.md) | darn · light | starting · Worktree-Create | neve |  | 38m<br>38m | gate, farm, cwd |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **No named glyph alphabet outside the alphabet registry and the plan kinds, and a TypeScript lens set** | [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md)<br>[Sketch](decision-glyph-alphabet-neutral.md) | darn · light |  | 1 |  | 38m<br>38m | parsers, webster, quarry, lenses, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The import closure is shared in importimpact, and the node-dist toolchain kind** | [`import-closure-node-dist`](design-import-closure-node-dist.md)<br>[Sketch](decision-import-closure-node-dist.md) | darn · light | T1<br>T6 |  |  | 38m<br>38m | gate, farm, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Language-neutral card seeds, the typescript-test-files scope kind and the typescript row** | [`typescript-scope-row`](design-typescript-scope-row.md)<br>[Sketch](decision-typescript-scope-row.md) | darn · light | T13<br>T1<br>T6 |  |  | 38m<br>38m | gate, parsers |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | T14<br>T1<br>T6<br>T13 |  |  | 38m<br>38m | farm, gate, pattern |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15<br>T11<br>T1<br>T13<br>T14 |  |  | 38m<br>38m | gate, loom, stencil, darn, docs |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T1<br>T6<br>T13<br>T14<br>T15 |  |  | 38m<br>38m | quarry, parsers, gate, docs |
