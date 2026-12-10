verdict: fixed

## Parent changes

## Fixes

- c77328bc4 — `TestTapestryBlocks/rows` (`internal/loomrecipe`) failed because the fixture `testdata/tapestry-rows-before-motif.yaml` still set Code-Bouncer's `rubric_stencil` to `loom-rubric-code-review`. The task's change to `contracts/recipes/arras-recipe.yaml` sets it to `loom-rubric-code-review-brief`. The fixture now sets the brief stencil and carries the recipe's comment. No check was loosened.
- b85a45760 — `TestBouncerEntry_ParentNamePassesToJudgePrompt/WithParent` (`internal/shedrecipe`) recorded no judge spec because the Bouncer's judge prompt now renders `parentdirective.HandBack`, which reads `parent-directive-handback`, while the test seeded only `parent-directive-parent` and its operator-ban stencil. The test now seeds the hand-back stencil, and the assertion is unchanged. No check was loosened.
- 2f32a4a26 — `TestRenderPrompts/cold fixer prompt carries a declared PATTERN change when PATTERN is active` (`internal/websterengine`) expected the inlined PATTERN overview text `some constraints`. The task moved the cold gate fixer to the `pattern-directive-fixer` stencil, which points at `PATTERN.md` instead of inlining it. The case now asserts the fixer directive's heading, asserts that the overview text is absent, and keeps the declared-changes order check. No check was loosened. The overview check is reversed to match the intended behaviour.
- `./internal/loomrecipe`, `./internal/shedrecipe` and `./internal/websterengine` pass at tier 2.
