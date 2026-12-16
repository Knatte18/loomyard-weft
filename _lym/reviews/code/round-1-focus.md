---
round: 1
focus:
  - "contracts/stencils/loom/loom-rubric-code-review.md, bullet 'Comment-convention compliance': does the new text replace both sentences the goal names with one scribe sentence, keep the line-width and line-break sentences, and read as a single coherent bullet (the diff splits it over two lines with a trailing semicolon)?"
  - "Same bullet: it now says 'new or changed comment' where the old text said 'doc comment'. Does the goal ask for that widening, and does the wording name scribe:code-quality and the language's comment skill as the goal describes?"
  - "contracts/stencils/rubric_test.go TestLoomRubrics: does the new commentSkill check pin the changed sentence, would it fail against the old text, and is the table-field addition proportionate (test economy)? Is the header and doc-comment addition consistent with the file's conventions and with scribe comment rules?"
  - "Other rubric stencils and any sibling text (for example the brief rubric's dimension list and other loom stencils or specs that restate the old 'target repository's own standard' rule): was a call site that still carries the old rule missed?"
  - "Commit message 61c738f88: does the body and the Root-Cause trailer match what the diff changes?"
---

Small two-file change; the focus is wording fidelity to the goal and whether the test pins it.
