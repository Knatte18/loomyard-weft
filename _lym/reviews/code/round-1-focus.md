---
round: 1
focus:
  - "internal/loomcli/smoke_recordseedresume_test.go: does reading stdout alone remove the timing dependence behind the Tapestry subtest's failure, or does the test still rest on another one (driver spawn, the waitForCurrentProducer waits, the expected resume message, stderr-reporting paths that also change the exit code)?"
  - "internal/testkit/lymbin/lymbin.go: do the combined runners keep their behaviour after moving from CombinedOutput to runInto (stream ordering through one shared buffer, group kill, timeout error text, exit codes, start failures), and does RunWithEnvSplit honour what its doc comment states?"
  - "internal/testkit/lymbin/lymbin_integration_test.go: do the changed assertions in the renamed environment test stay at least as tight as at the review base, and does the ordering they assert hold deterministically?"
  - "_lym/landing/summary.md and the commit messages: check each claim against the diff and the tree, in particular that no other internal/loomcli test decodes an envelope from a real subprocess's combined output, the account of the older failures, the Root-Cause trailer, and the Merge danger lines."
---

Seed focus for round 1.
The answer key is a decision record alone, asking to find the timing the subtest depends on and make it deterministic.
