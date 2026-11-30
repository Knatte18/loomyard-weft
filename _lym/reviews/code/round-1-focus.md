---
round: 1
focus:
  - "internal/loomshed/dependencyawait.go `Call`: for a crash, error, Stuck or pause between each pair of steps (park-mark clear, merge, merge record write, merged tip mark, aligned tip, ahead_of clear, settle), what does the re-entry do, including when a dependency has become pending again or `depends_on` changed, and does it still match D3 and D5 step 3?"
  - "internal/landingshed/parentmerge.go `MergeParent`: compare it step by step with Parent-Align's own merge (status commit, paused parent lock wait, ancestor check, pre-merge clear, resolver and merge fixer, merge record fields, fast-forward result). Can it do what the entry rules out for this step?"
  - "internal/landingshed/parentmerge.go `headAheadReason` and internal/loomcli/landingdeps.go `parentFailedPushWayForward`: are the three Stuck kinds classified correctly for mixed commit sets, merge commits and a records-branch push record, and can each named way forward be followed from the state that produced it?"
  - "internal/landingshed `BranchPoint` and its readers (pairMergeBase, the drift verbs' gitFacts, codeBranchHoldsOwnCommit, taskMergeBase): is the merge record's merged tip right in every state where that record exists, including one left by Parent-Align or an earlier run, and in every consumer of pairMergeBase?"
  - "internal/loomcli/aheadwiring.go `aheadCheckGotoGuard` and settledguard.go: does the refusal fire exactly when the code branch holds a commit of its own, behave right when the branch point cannot be read, and name a way forward that the goto verb admits?"
  - "internal/battenshed/innerrun.go `progressTime` with internal/battencli/wire.go `ChildProgress`: given when the child writes its record relative to the spawn and to the times Call samples, is a yielding Ahead-Check re-called until snapshot_wait_min passes under every ordering, and does the new test drive that ordering?"
  - "contracts/recipes/jacquard-recipe.yaml and the DependencyAwait registry row: do the two new rows, the on_done and on_reroute edges and every place that enumerates or orders recipe rows (goto, rewind, settle records, interrupt policy, reporting) agree with the entry and the repository's PATTERN entries?"
  - "The tests against the two acceptance criteria and the entry's Takes and Delivers text: which named behaviour has no test, including the capture through the detached child, the local parent behind origin, the three Stuck rows at Ahead-Await and a later Dependency-Await on a settled record? Check what _lym/landing/summary.md says about test coverage and design against the diff."
---

Seed focus for the whole range.
The entries name where to look; none states a verdict.
