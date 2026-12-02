---
round: 2
focus:
  - "internal/fabricengine/broadrig_test.go and broadlocks_test.go: in a counting run (FABRICENGINE_TRACE2_ROOT set), does any git process the test goroutine starts while a verb is parked on a lock carry the LYM_FIXTURE_GIT marker, so per-verb counts hold only the verb's own processes?"
  - "internal/fabricengine/broadsync_test.go, TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection: does the test cover every rejection class PushPairAnchored produces, or does the change description's one-row-per-class claim name only the classes covered?"
  - "pattern/PATTERN-single-repo-hub.md and pattern/PATTERN-run-fsm.md: does any sentence still cite an engine test that no longer exists in internal/fabricengine?"
  - "internal/fabricengine/commit.go, destroy.go, junction.go and corrindex.go: do any comments claim a test swaps, uses or exercises a seam that no remaining test sets?"
---

Focus names the sites where round 1 found problems, so a fresh reviewer settles whether they are corrected.
