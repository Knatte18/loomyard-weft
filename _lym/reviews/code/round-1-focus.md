---
round: 1
focus:
  - "internal/stencilstore/engineblock.go: does ReadForEngine resolve fragment includes in every stencil, and is the one-more-level nesting limit enforced, with cycles and a missing fragment ending in an error rather than a loop or silent drop?"
  - "internal/shedadapters (bouncer.go, bouncerdecision.go, bouncerverify.go, burlerreview.go, rubric.go, escalation.go) and internal/shedarbiter/prompt.go: does every read of a stencil go through stencilstore.ReadForEngine, and does each call pass the engine of the seat it renders for, not a default or the wrong seat's engine? Check for a remaining direct read that skips includes."
  - "internal/shedrecipe/entries_burler.go: does the new engine plumbing hand each seat its own engine, and do the call sites in the recipe tests match?"
  - "Tests in rubric_test.go, burlerreview_test.go, engineblock_test.go and entries_multillm_test.go: do they still check what their names say, and do they cover the include and nesting paths, or only the unchanged paths?"
  - "pattern/PATTERN-stencil-ownership.md, internal/stencilstore/doc.go and the docs/research edits: does the declared PATTERN change land and agree with the code, and do comments follow the repository's comment convention?"
  - "Commit messages and any departures from the goal in the decision record: is the diff limited to task 2, with nothing from the other four tasks in the series?"
---

Seed focus from the decision record's goal and the diff stat. The record has no rulings, so nothing is settled yet.
