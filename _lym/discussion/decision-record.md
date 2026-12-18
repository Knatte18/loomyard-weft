## Goal

```markdown
## Source

`docs/research/one-instruction-per-job.md`, task 4 of five that change `contracts/stencils` in series.

## What to build

State the rules for changing code once each, as the report's shared texts give them:
jobs 7 to 13, with rows 4 to 6 of its first table.
Every stencil that states one of them today, the arbiter's and the Bouncer's copies included, includes the shared fragment instead.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-992085 -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run stencil-shared-code-rules: Keep the diff. Weaver stays stricter than Webster: a batch reports OK only when every gate passed, as weaver-template-batch states with its reason. Making Weaver report OK over failures its cards did not cause would change internal/weaverengine's verdict logic, which goes beyond this task's goal of stating each rule once.
  Follow-up work outside the run, filed as the board note stencil-shared-c-followup-992085 (Settle study decision 2, Weaver OK over unrelated gate failures).
<!-- /lym:ruling arbiter-r1-992085 -->

<!-- lym:ruling arbiter-r1-c74576 -->
- Ruled by arbiter on 2026-12-18, on finding F6, at round 1 at Code-Bouncer of run stencil-shared-code-rules: Keep the two stencils, twill-writer-fork and twill-writer-fork-gated. Their resume rules stand once in twill-fragment-writer-fork-resume. The validator's steps differ in five places, and merging them behind a marker would move instruction text into Go strings that the scan cannot read. The 8 remaining shared lines stay pinned in the shrinking repeated-line list.
<!-- /lym:ruling arbiter-r1-c74576 -->
