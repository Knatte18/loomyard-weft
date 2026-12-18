---
round: 1
focus:
  - "PATTERN.md, all 40 rewritten entries: compare each old and new line clause by clause. Does any rewrite drop, widen, narrow or invert a rule (a lost exception, actor, condition, 'only', or prohibition), when the decision record asks for the rules to stay unchanged?"
  - "PATTERN.md against pattern/*.md: commit b50290cda says every dropped detail is already stated in the entry's background file. Check each removed clause against that file. Is the clause there, with the same strength, and does a reader of it learn that it is binding?"
  - "PATTERN.md entries whose new text points at the background for a rule's content (for example PATTERN-github-auth's 'callers the background names'): can a reader still tell from the entry when it applies and what is forbidden, and does the background really hold that list?"
  - "PATTERN.md entries marked (test), and any test, lint, stencil, spec, doc or code comment that reads or quotes the removed entry wording: does each still match the entry, and do the changed packages or files have tests that need running?"
  - "PATTERN.md scope: were all the long entries shortened, including ones the diff leaves untouched, does the result meet the margin under the headroom line that the decision record names, and are commit b50290cda's byte figures correct when measured?"
  - "contracts/stencils/pattern/pattern-directive-designer.md and contracts/specs/loom-discussion-spec.md: does the new instruction agree with the headroom lint (internal/patternlint), the pattern-entry line cap and the spec's `changes` bullet shape? Can a designer tell from it where the headroom line is and how to know it would be passed, and does it hold in every repository that receives this stencil, including entries kept in PATTERN.local.md?"
  - "The rest of the design-to-review flow (other stencils, specs and rubrics that handle `## PATTERN changes`, the plan and card steps, the lint's way-forward text): does any other place need to agree with the new 'list the entries you shorten' rule for a declared shortening to be carried out and accepted?"
---

Seed pass: no round has been judged yet.

The decision record holds only its Goal section; Scope, Decisions and Constraints are empty, so the Goal is the answer key: shorten the long entries while leaving the rules unchanged, reach a margin under the line, and have a Discussion that declares a new entry state what it shortens.
