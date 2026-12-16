# Make the code rubric hold comments to scribe

`code-rubric-comments-scribe` · Task · bug, stencil, burler · running · Code-Burler-Review

`contracts/stencils/loom/loom-rubric-code-review.md`, bullet "Comment-convention compliance", tells the reviewer that a new or changed doc comment follows the target repository's own conventions, its constraints document and the conventions the surrounding code follows, and ends with "This rubric checks compliance with the target repository's own standard, not loomyard's". Both sentences contradict scribe, which alone governs comments through scribe:code-quality and the language's comment skill. In a file full of long comments the bullet lets a reviewer pass another one: in a C# hub one doc comment grew from 82 to 126 to 136 lines over three landed changes, against the ten to fifteen lines scribe:code-quality gives. The text dates from 8eca0ed3b.

Fix: replace both sentences with one saying that new and changed comments follow scribe, and that the style of the surrounding code is never a reason to depart from it. The line-width and line-break sentences stay.

Reported by the mo hub's orch on osl46.