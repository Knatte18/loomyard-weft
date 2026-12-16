# Hold new and changed comments to scribe in the Code-Review rubric

The "Comment-convention compliance" bullet of the Code-Review rubric told the reviewer to judge a new or changed doc comment
by the target repository's own conventions, including its constraints document and the style of the surrounding code,
and closed with "This rubric checks compliance with the target repository's own standard, not loomyard's".
That contradicted scribe, which alone governs comments through `scribe:code-quality` and the language's comment skill.
In a file full of long comments the bullet let a reviewer pass another long one:
one C# doc comment grew from 82 to 126 to 136 lines over three landed changes,
against the ten to fifteen lines `scribe:code-quality` gives.

In `contracts/stencils/loom/loom-rubric-code-review.md`, one sentence replaces both:
a new or changed comment follows scribe, as `scribe:code-quality` and the comment skill of the diff's language define it,
and the style of the surrounding code is never a reason to depart from it.
The line-width and line-break sentences stay.

## Design decisions

- The bullet now covers every new or changed comment, inline ones included, not only doc comments, since scribe governs both.
- The bullet keeps its name, so `loom-rubric-code-review-brief.md`, which lists the dimensions by name, needs no change.

## Merge danger

**Door:** two-way
**Blast radius:** review
