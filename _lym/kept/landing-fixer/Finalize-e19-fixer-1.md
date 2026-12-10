verdict: fixed

## Parent changes

## Fixes

- c77328bc4 — `TestTapestryBlocks/rows` failed because the fixture `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` still set Code-Bouncer's `rubric_stencil` to `loom-rubric-code-review`, but the task's change to `contracts/recipes/arras-recipe.yaml` sets it to `loom-rubric-code-review-brief`. The fixture now sets the brief stencil and carries the same comment as the recipe. No check was loosened. `./internal/loomrecipe` passes at tier 0 and tier 2.
