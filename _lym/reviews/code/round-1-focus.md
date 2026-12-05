---
round: 1
focus:
  - "internal/fabricengine/clone.go: does the tag-tree rule count a local tag as pushed only when origin holds a tag of the same name and the same tree, and still count a tag with no such origin tag, a different tree or a failed fetch as work?"
  - "internal/fabricengine/clone.go: does the FETCH_HEAD-only fetch of origin's commits leave refs, tags and the store's other state unchanged, and does a fetch failure surface instead of reading as clean?"
  - "internal/runprofile/reinterpret.go: does the flat-to-per-recipe profile reinterpretation replace only flat profiles the template names, leave per-recipe profiles and unnamed flat ones as they were, flag each with its fix, and run once without losing user data?"
  - "internal/configengine and internal/fabricengine/junctionnames.go: does the old-layout test (a _board directory, no _bolt) fire only for that case, so other absent-board cases keep naming the worktree reconcile, and does the NoBoard reason reach every refusal that named reconcile?"
  - "Commit-message trailers: does each Root-Cause trailer name the defect its diff removes, and is every widened or removed assertion in a test that exists at the review base backed by a Loosened-Check trailer?"
  - "Tests against the repository's few-broad-tests rule: do the new reinterpret and missing-Bolt integration cases duplicate coverage, assert static prose, or compute the expected value the way the code does?"
  - "Doc and constraint upkeep: do the doc.go and lymdirs changes and the unlocked-fetch allowlist change agree with the code, and do the changed docs avoid naming the tooling that wrote the change?"
---

The decision record holds the board entry alone, with three asks: name the way forward for an old-layout hub, carry old-shape profiles over, and count a tag with an equal tree on origin as pushed in `clone --reset`.
Each focus entry maps to one ask, plus the review-range checks on trailers, tests and docs.
