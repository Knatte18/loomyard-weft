---
round: 1
focus:
  - "internal/gatecli/heavytree_test.go: does the unit bound hold under -parallel=12 (acquire and release paired on every path, no deadlock when a test needing two units waits while others hold one, units taken before the runner lease)?"
  - "Every test that starts a gate call or a farm server: does each take the right number of heavy-tree units (gate test 1, farm test 2), and does any starting process trees skip the bound?"
  - "internal/testkit/lymbin/lymbin.go: does the streamed copy keep file mode, close and sync handles, clean up a partial file on error, and stay safe when parallel tests install the same binary?"
  - "internal/gatecli/farmrun_integration_linux_test.go: does TestFarmRunMatchesLocal's wait for an empty farm actually remove the machine-choice race, with a bounded wait and a clear failure, and does it keep checking what its name states?"
  - "Farm tests asserting a farm host: do all of them print the inner gate output and the fallback reason on a miss, including TestFarmRunPassIsCarried, farmroute and pair tests?"
  - "Scope against the answer key: the record asks to lower gate.memory_quit_mb back to 4096 and to examine the dial or grant timeouts in farmroute.go; does the diff or its commit messages account for each, or leave it unaddressed?"
  - "Loosened checks: does any test that exists at the base lose or widen an assertion, tolerance or timeout without a Loosened-Check trailer?"
  - "Test economy: does the new heavytree_test.go test its helper by calculating the expected values the way the code does, or add tests that duplicate existing coverage?"
---

The record's decision entry rules out Red-first, so the absence of a failing test on the merge base is no finding.
Commit-message claims about memory peaks carry no before and after figures; check whether any is an unbacked improvement claim.
