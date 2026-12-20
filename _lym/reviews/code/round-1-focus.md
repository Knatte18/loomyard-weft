---
round: 1
focus:
  - "internal/heddleengine/seam_integration_test.go, requireRenderAtPrime closing TestSeam_PullTakeIn: compare with the deleted render_integration_test.go NoAnchor row and settle whether every rule it checked is still checked on a hub that has already been pulled, rendered and given a codex-only store, including whether any assertion can now be satisfied by state left by earlier steps."
  - "internal/heddleengine/seam_integration_test.go, TestAnchoredHub_RenderAndClone: compare with the deleted TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam and Anchored row, and settle whether cloning the remotes of a copied, already-rendered anchored template still tests what the clone test tested, and whether the path built from the clone envelope's anchor is right and cannot pass vacuously."
  - "internal/heddleengine/seam_integration_test.go, TestSeam_PullTakeIn: settle whether the plain code-remote clone and pushHeddleFile called with the hub itself still stand for another machine as hubforge.CloneSecond did, for both the take-in render and the Bolt-pull-renders-nothing check."
  - "internal/heddleengine/boltreplay_integration_test.go, TestBoltReplayOfHeddleEntries: settle whether the second step still produces the same conflict and checks the same outcomes (kept value, tagged original, captured log) starting from the first step's board, tags and remote state."
  - "_lym/landing/summary.md against the decision record's Measure section: settle whether the after figures and the statements about the tree they came from and the unrun fixed tree meet what the record asks, and whether the description's claims (hub clone counts, every rule kept) match the diff."
  - "Header and doc comments of the two changed test files: settle whether each still describes what its test now does and follows the repository's comment conventions."
---

The diff is test-only: two commits folding heddleengine's hub tests and deleting one test file.
The main risk is a rule that is weakened by moving onto a shared, already-used fixture.
