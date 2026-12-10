---
round: 2
focus:
  - "In internal/heddleengine/replayer_test.go, TestReplayer's NameAndClaims subtest: does it now fail when Replayer.Claims stops claiming ORCH.md at the Bolt checkout root, and does it assert that a nested path such as sub/ORCH.md is not claimed, without installing a process-wide orch role reader in the package's parallel tests?"
  - "In internal/heddleengine/orchprompt_test.go, TestRenderOrchPrompt: does it still pin only data (entries under slug and source, their order, the widened fence, the escaped pipe, the role placed after the entries) and no longer the file's title or the role section's heading sentence?"
---

Both entries cover fixes made after round 1's review, which no fresh reviewer has read.
