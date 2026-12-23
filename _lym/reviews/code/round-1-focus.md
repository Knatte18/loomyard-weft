---
round: 1
focus:
  - "Hand-back coverage behind the new Closed test (internal/shedarbiter/call.go Settle, internal/sheddriver/settle.go HandedBackSince): does every path that posts an arbiter's question to the parent, watched by a batten or not, append a hand-back record for the attempt's stop key later than its SpawnedAt, so no already-posted attempt can still settle a later stop?"
  - "Re-entry without a new halt: after a hand-back record exists, can a driver restart, a re-run of `lym loom arbiter` or a batten re-judge of the same halt now spawn a second arbiter, spend budget or post a second question, and do the help text, doc.go files and remaining comments on attempt reuse agree with what happens?"
  - "Same staleness outside the arbiter: does any other source of a post's question or hand-on (tackler attempt, relay, circling decision, drive report Question, batten's own notice) still select an earlier halt's record by stop key alone?"
  - "The Expected section of the decision record, against the diff: for a halt with no question written for it (spawn budget spent, arbiter refusal or failure), does the post carry that halt's own reason and report, including a path to what the fixer report offers?"
  - "Notice text in internal/sheddriver/drivehandback.go driveNotices: what do the Reason clause's wording and length look like for an empty, punctuated or very long stop reason, and for each stop kind that sends a question or run-stopped notice; do the tests check the run-stopped form as well as the question form?"
  - "Regression coverage: do the call_test.go rerun case and the pair-hub wiring subtest each fail without the fix, on both the loomcli and battencli wirings, and does the renamed subtest still check the network wait it checked before?"
---

Seed pass over commit c885b93f7. The decision record holds only the Goal, so the answer key is its "What was seen" and "Expected" text. The entries are questions to settle, not findings.
