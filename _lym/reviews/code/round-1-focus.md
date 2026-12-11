---
round: 1
focus:
  - "internal/autonomyengine/prune.go: does the pruning cover both forwards (settled or past the retention bound) and answerer directories (answered, handed on, or past the same bound), as the Goal's Idea asks? Check that nothing live or unsettled is removed, and that the age test and the removal paths cannot race with a writer."
  - "internal/autonomyengine/relay.go and mailbox.go: do the settle and hand-on paths remove the forward or answerer directory at the right moment, and do they handle the error and partial-failure cases?"
  - "internal/autonomyengine/module.go: is the prune wired into the dobby's routine sweep (and `lym cleanup`, if the Goal's Idea calls for it), and does it run on the intended cadence?"
  - "Tests in module_test.go and answerer_test.go: do they still check what their names say, and do they exercise the prune path itself (including the retention bound) rather than skipping it?"
  - "Docs (docs/overview.md, docs/research/README.md, docs/research/bug-hunt-sessions.md, doc.go): do they match the code's behaviour and drop the 'never pruned' claim consistently? Check the retention-bound figures quoted in them against the code."
  - "The decision record's Scope, Decisions and Acceptance sections are empty: is the diff's scope limited to the Goal, with no unrelated change, and are departures from the Goal explained in the commit messages?"
---

Seed focus for round 1. The answer key is the Goal text alone, with no plan.
