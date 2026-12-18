---
round: 2
focus:
  - "In internal/loomcli/wiringfamily_pairbudget_test.go, wiringHardenerRecipe: does any test fail if recipeTrees (internal/loomcli/hardenwiring.go) reads darn.yaml instead of hardener.yaml for a recipe with the harden-fix engine? Also check that the later steps sharing the same pair copy, which commit under tools/ or rank core/, still assert what their names say."
  - "In internal/loomcli/finalize_queue_integration_test.go (AFailedEntryRemovalKeepsDone) and internal/loomcli/finalize_queue_bisect_test.go (ACulpritLeaderLandsNothingAndGoesToItsFixer): these two subtests are kept, while decision D3 names four queue flows and says every other subtest of the four queue and index-row tests goes. Is there a ruling in the decision record's Rulings section that covers them, and does _lym/landing/summary.md agree with what the code keeps?"
  - "In internal/loomcli/pawlwiring.go, the HeadHoldsCommitsNotIn call, and the other D5 files: is every local-branch ref built through loomcore.LocalBranchRef (internal/loomcore/landingreads.go)?"
  - "Across the tests this diff removes from internal/loomcli: is each dropped assertion still held by a named test elsewhere, and where one is not, does a Loosened-Check trailer name the removal?"
---

The first entry is the open gating point.
The last one covers the same kind of gap in the other removed assertions.
