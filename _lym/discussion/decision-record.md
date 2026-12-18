## Goal

```markdown
## Source

`docs/research/one-instruction-per-job.md`, task 2 of five that change `contracts/stencils` in series.

## What to build

Let every stencil include a fragment.
`ReadRubric`, the Bouncer and `internal/shedarbiter` read through `stencilstore.ReadForEngine`,
each given the engine of the seat it renders for.
A fragment may include one more level.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-8de9a0 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run stencil-fragment-includes: Keep the three-reader reading (option a). The board entry names exactly ReadRubric, the Bouncer and internal/shedarbiter as the readers that move to stencilstore.ReadForEngine, so the other plain stencilstore.Read callers stay unchanged in this task.
<!-- /lym:ruling arbiter-r1-8de9a0 -->
