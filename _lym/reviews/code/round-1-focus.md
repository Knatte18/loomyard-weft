---
round: 1
focus:
  - "Record lifecycle (internal/loomshed/verifygate.go, internal/shedrecipe/entries_gate.go): for every row that builds the verify gate with recordsUnrun=true and every way an arrival can pass (full run, verified-tree skip, failed-tests-alone run, empty tree-scoped command), does the record the review reads still name what the current change leaves unrun? Include a later pass of a key whose scope names no unrun tests."
  - "Log to record path (internal/gateslot/unruntests.go, internal/gatecli/run.go): does the verify log of a real `lym gate test --wait --gate <key>` call carry the unrun lines in a form UnrunTestLines matches? The new loomshed test feeds the line through `echo`."
  - "Review consumption (internal/shedrecipe/entries_burler.go, internal/shedadapters/rubric.go, both Code-Review rubric stencils): does every Code-Review reader and judge that gets the rubric, Bouncer rows as well as Burler rows and both the full and brief forms, receive the record and an instruction that makes sense for it?"
  - "Printing for all scope forms (internal/gatecli/run.go): unrunEditedTestLines is no longer guarded by scope form. Which forms other than --card and a --gate key of scope own can reach it with changed files and modules set, and is that intended?"
  - "Scope own (internal/gatecli/scope.go): check mergedModules, cardChanges and withEditedTiers on a key widened by gate.risk.high_paths, on a change spanning several modules or none, under a non-go scoper, and with --stop-on-fail or explicit tier arguments. Do the doc statements in doc.go, stepsdoc.go and template.yaml match?"
  - "Marker change (cmd/lym/testonlycode_linux_test.go): with `//lym:only darn-guards upkeep`, what happens to gate calls in a hub whose gate.gates declares no darn-guards key, given the rule on a marker naming an undeclared key? Do this repository's own gate settings and pattern text agree with the new marker?"
  - "Test coverage of Decision C: is there a test that fails if the production wiring passes recordsUnrun wrongly or reviewRubricNotes stops reading the record?"
---

Seed focus for round 1, drawn from the decision record (Decisions A, B and C) and the committed diff. No finding is asserted here.
