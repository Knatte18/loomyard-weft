---
round: 1
focus:
  - "internal/fabricengine/clone.go, earlierLayoutLockFiles: check the list against git history of what earlier binaries wrote and excluded (seedWeftArtifactExcludes and its predecessors, in each of the three stores). Is any leftover missing that still refuses a plain --reset on an old hub, and is any listed name one that no earlier layout wrote?"
  - "internal/fabricengine/clone.go, earlierLayoutLockFiles: does current code still write a file of any listed name inside a checkout, which would falsify the comment and doc.go's 'No current code writes those lock files'?"
  - "internal/fabricengine/clone.go, mayHoldWork and ignoredWork: trace what git's --directory listing returns when a wholly ignored directory holds only listed lock files, or lock files beside written paths. Does a plain --reset then still refuse, given that old locks sat beside records under _lym?"
  - "internal/fabricengine/clone.go, mayHoldWork: matching by base name at any depth in every store, including the prime code store, skips files the reset then deletes unnamed. Is that reach licensed by the board entry's 'known leftovers of earlier layouts', and do links, directories and nested paths of a listed name behave as the comments say?"
  - "clone_singlerepo_integration_test.go, ResetProceedsOverTheLockFilesAnEarlierLayoutLeft: does it cover each distinct path through the new skip, including a nested location, and would it fail without the change in each of the three stores? Also check that no assertion present at the review base was removed or loosened."
  - "Root-Cause trailer, _lym/landing/summary.md, doc.go and SANDBOX-FABRIC-SUITE.md step F12: check each claim against the diff and the base code, including the claim about which names the earlier exclude seeding wrote and the two-way, 'fabric' merge-danger call for a change that widens what --reset deletes."
---

Seed focus for round 1, from the board entry and the committed diff.
The entry allows either skipping the leftovers in the work check or removing them in a reconcile step.
The diff takes the skip.
