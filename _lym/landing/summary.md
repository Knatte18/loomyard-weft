# Hold new and changed comments to scribe in the Code-Review rubric

The Code-Review rubric's "Comment-convention compliance" bullet told the reviewer that a new or changed doc comment follows the target repository's own conventions,
its constraints document and the conventions the surrounding code already follows,
and closed with "This rubric checks compliance with the target repository's own standard, not loomyard's".
Both sentences contradicted scribe, which alone governs comments through `scribe:code-quality` and the language's comment skill.
In a file full of long comments the bullet let a reviewer pass another long one:
one C# doc comment grew from 82 to 126 to 136 lines over three landed changes, against the ten to fifteen lines `scribe:code-quality` sets.

## Changes

- `contracts/stencils/loom/loom-rubric-code-review.md`: the two sentences become one,
  saying that a new or changed comment follows scribe, as `scribe:code-quality` and the comment skill of the diff's language define it,
  and that the style of the surrounding code is never a reason to depart from it.
  The line-width and line-break sentences stay.
  The bullet's name is unchanged, so the brief form that repeats the dimension names needs no change.
- `contracts/stencils/rubric_test.go`: `TestLoomRubrics` gains a `commentSkill` column and asserts the rendered Code-Review rubric names `scribe:code-quality`.
  The row fails on the old rubric and passes with the fix.

## Design decisions

- The bullet now covers every new or changed comment, inline ones included, not only doc comments, since scribe governs both.
- The test pins the pointer to `scribe:code-quality` alone, not the bullet's wording, so a rewording that keeps the rule does not break it.

## Merge danger

**Door:** two-way
**Blast radius:** review
