---
round: 1
focus:
  - "internal/fabriccli/fabric.go runReconcile, hubConfigHeal.outcome and reconcileReport: does the refactor keep the old verb's behaviour? Compare the old firstFailure switch (commit failure, skipped heal, push after a clean commit) with the new heal construction, including the push attempt only when there is no commit error and no skip, the order of failures (pair error over heal failure), and the fields on both paths."
  - "internal/fabriccli/merge_verbs.go writeMergeEnvelope and mergeInChecksInFlight: does every merge verb still set the same exit and envelope as setMergeExit did, and does the merge-stage switch rewrite keep one SetExit per path with nothing printed twice or skipped?"
  - "Tier1 tests the diff deletes or shrinks (hubmutation, mergescenario, adoptremote, hubpull, worktreeseam, cleanhub, cli_test.go): for each removed assertion or step, find the test at tier0 or tier1 that still holds the same behaviour no looser. Is any pinned behaviour now covered nowhere?"
  - "internal/fabriccli/verbdecisions_test.go: do the new tier0 tests assert independent literal values, or compute the expected value the way the code does? Do they duplicate coverage an existing test already holds (test economy)?"
  - "Shared-rig tier1 tests: does sharing one hub, pair or clone across steps leave an order dependency that can hide a failure or make a later step pass for the wrong reason, and does each test still check what its name and doc comment state?"
  - "_lym/landing/summary.md and commit messages: do the before and after times carry two runs each at both tiers as the task asks, and does each claim (test and builder-call counts, removed rows covered elsewhere, the reconcile and merge behaviour unchanged) match the diff? Check the Merge danger section's door and blast radius against what the diff touches."
  - "docs/research/README.md and docs/research/speed/test-time-remeasure-2026-12-06/report.md: does the edit record the change without naming the tooling, and is any quoted figure whose measured case the diff changed re-measured or dropped?"
---

Round 1 seed: the production change is small and behaviour-preserving by claim, so correctness of the extraction comes first.
The bulk of the diff is test removal, so coverage retention at the cheapest tier is the second question.
