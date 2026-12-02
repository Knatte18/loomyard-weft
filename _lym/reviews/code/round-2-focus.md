---
round: 2
focus:
  - "internal/fabricengine/snapshotread.go: does every function the diff adds, `snapshotReader.branchExists` included, have a caller reachable from a `main` package, as PATTERN-test-only-code requires?"
  - "internal/fabricengine remove.go, add.go, checkout.go, cleanup.go, reconcile.go, remoteteardown.go: does every read helper that a registered field read of a moved verb calls take its repository handle and branch reads from the verb's `*snapshotReader`, with the git fallback on non-files ref storage, rather than `gitrepo.New` or go-git `BranchExists`, `RefSHA` and `HeadRef` directly? Runners and pre-rule reads are out of this question."
  - "internal/fabricengine tests: does a test drive `Topology.DiscardTaskBranch` over real repositories, covering a kept unlanded branch and a deleted landed branch, and does a test drive the takeover landing through a rejected push with a retry? Judge against the test-economy rules, and check the builder-call cap still holds."
  - "internal/gitrepo/remote.go `LocalConfig`: how does it behave on a repository go-git cannot open, on repeated `[branch \"x\"]` blocks, and on a key with an empty last part such as `branch.x.`, compared with its doc comment and with what `git config` returns?"
  - "internal/fabricengine/snapshotread.go `readFields`: is a multi-store field's failure list flattened so `recordTransportFailures` classifies it the way the old reader did?"
---

Round 2 targets the code a fixer changes after round 1, plus the recurring risk areas of the moved reads.
