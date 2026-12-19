---
round: 1
focus:
  - "Behaviour coverage: map each deleted tier1 test and subtest (base 0809ebc34, internal/battencli/*_integration_test.go) to an asserting step in the new flow files. Check the assertions, not only the calls, with lifecycle, cancel, dobbyruns, catchup and startguard first. Is any behaviour lost without the change description naming why?"
  - "Preconditions under shared fixtures: does each step still set up the state its assertion depends on, or can it pass because an earlier step left a refusal, record, pair, branch or recorder entry behind (or had already consumed one)? Look most at negative assertions: nothing written, nothing pushed, pair still stands."
  - "Isolation between steps and flows: trace shared-hub mutations (t.Cleanup restores, installed seams, recorders, held locks, Setenv, remote URL and checkout changes) in the parallel and serial flows. Does a failing or filtered step corrupt or mask a later one? Compare with what 3e0753b25 and 5a74fcf57 fixed."
  - "Done-when figure: the record asks for git calls per tier run to fall by at least half, and the docs/research edits say no after figure was measured. Settle from the fixture sites in the diff (hub copies, pair creations, teardowns, repeated verb runs) whether flows still rebuild or re-run what they could share, and whether the docs entries state what landed accurately."
  - "Names and references: do comments, pattern/ and docs/ still name deleted tests, helpers or templates? Does the flow and subtest path in pattern/PATTERN-pair-remote.md resolve to a step that asserts the records-prime refusal? Do the new test and helper comments match what their steps do?"
  - "Test tier and economy: do the moved and new files keep the right tier guards and build tags, is the tier0 set untouched apart from the wire_seams_test.go env isolation, and is any template, helper or flow in flowrig_integration_test.go unused or duplicated?"
---

Seed focus for round 1.
The diff is almost all test code, replacing many narrow tests with shared-fixture flows, so the main risks are coverage silently lost and assertions made vacuous by state carried between steps.
