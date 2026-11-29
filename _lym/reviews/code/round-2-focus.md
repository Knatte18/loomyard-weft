---
round: 2
focus:
  - "internal/runplan/verifyparse.go, ParseVerifyRun: on a log in the shape `lym gate test` writes (a subtest's message lines, its indented `--- FAIL: TestA/sub` header, another package's `ok` line, the parent's column-0 header, the package `FAIL` line, then the gate's failure report), which test identities and Tail come out, and does a test row reproduce that shape? Compare with what the answer key asks the identities to be taken from."
  - "internal/runplan/verifyparse.go: with two or more failing packages and `ok` or no-test-files lines between their output, can a test header, or the crashed or summarized state, from one package be credited to another, adding or dropping an identity? Check also that the inline comments there claim only what holds."
  - "internal/loomshed/verifygate.go, failuresSection and outputAboveHeader: when another package's `ok` or no-test-files line sits between a failing test's output and its own package's `FAIL` line, does the Failures section still quote that output, and does a test pin it?"
  - "_lym/landing/summary.md: do the blast radius, the description of the parser change and the Open risks bullet match what the diff can break, given the consumers of ParseVerifyRun (webster, weaver, the loom verify gate, landing, failuretrace)?"
  - "internal/websterengine/batchfail_helper_test.go, failBatchFixture and TestFailBatch: does anything fail if the test under this fixture reaches git again, in a checkout that has a .git?"
---
