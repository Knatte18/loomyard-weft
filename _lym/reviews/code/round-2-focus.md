---
round: 2
focus:
  - "Every path that can push to, archive on or delete a branch on origin for a review pair (re-add via internal/battencli/readopt.go and internal/fabricengine/add.go readBranches, PushPairAnchored, the fabric cleanup sweep, ArchiveOwnerTips and hand-over, pairteardown.IsReview, discardTaskBranchIfPresent): does each honor the review mark, so the author's code or records branch is never pushed, archived or deleted, including once the pair and board entry are gone?"
  - "Worktree-Teardown's Level in internal/battencli/teardownpush.go: does it make a network or GitHub read while the hub's prime lock is held, and what happens to the finished run when that read fails?"
  - "Where sampler.land is read (internal/samplerengine/config.go and the settings lookup in internal/loomcli/wiring.go): can an ordinary, non-review sampler task end done without landing its work?"
  - "Tests added or changed in the diff (review_integration_test.go, internal/reviewtask/head_test.go, file_test.go): does each write other modules' records through their own writers and use recorded answers for GitHub, per PATTERN-test-stand-ins, and is the review label declared once per PATTERN-code-conventions?"
---

Focus for the round after a CONTINUE verdict. Each entry names where to look and the question to settle.
