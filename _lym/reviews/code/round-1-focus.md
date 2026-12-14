---
round: 1
focus:
  - "internal/tenting/tenting.go: hub_dir is filled with filepath.Dir(boltDir). Does that name the hub directory for every caller and hub shape that reaches forAgent, and is there any other path that fills the agent policy's placeholders, or any fixture policy that must declare hub_dir, which the diff missed?"
  - "internal/tenting/agentpolicy/grants.yaml: compare it with tenter's cli/testdata/lym-agent/grants.yaml at v0.5.1 in the module cache. Are the two equal, and does the version bump bring any other change that lym must follow?"
  - "Stated read boundaries: do any comments, package docs, docs files or policy header lines still say or assume that a tented session cannot read the prime, sibling worktrees or their records, now that the whole hub is readable?"
  - "internal/tenting/agentpolicy_hub_linux_test.go: does the test fail without the grant and fail if a write grant reached the prime or a sibling? Look at the skip on NotEnforced, the tier it is gated on, its cost, and whether it restates fixture setup that an existing helper in the package or testkit already provides."
  - "internal/tenting/testmain_test.go and commit 02c9fabaf: is the hermetic git environment change required by this diff, and does the commit message explain it as the repository's commit rules ask?"
---

Seed for round 1, from the decision record and a first read of the two commits. These are places to look, not findings.
