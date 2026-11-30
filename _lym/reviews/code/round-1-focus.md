---
round: 1
focus:
  - "internal/githubclient/githubclient_test.go, the two unheld subtests ('an unheld call keeps its deadline', 'a call admitted before the pause is neither held nor extended'): they asserted context.DeadlineExceeded at the base and now assert success plus the sent deadline. Do the Loosened-Check trailers of the range name this change and a measured cause for it, and does each subtest still check what its name states?"
  - "Same test, every assertion, limit or subtest removed or widened against the base: is each one named by a Loosened-Check trailer with a measured cause, or held no looser by another test? Check the measured figures the trailers quote against what the base test could produce."
  - "The held-call subtests against the authRT and pause-gate production code: do the Now seam, the one-hour client timeout and the recording inner transport let any assertion pass when the behaviour its name or the doc comment states is broken? In particular the client-timeout-from-release subtest, which bounds the sent deadline from one side only, and the exact moved-deadline check."
  - "'cancelled after release ends the call' and 'cancelled during the hold sends nothing': do they still tell cancellation apart from the other ways the call could end, and does any path now block for the one-hour timeout or race on state shared between the sleep seam, Now, the inner transport and the server handler?"
  - "The test's doc comment and inline comments: does each sentence match what the subtests assert?"
  - "_lym/landing/summary.md against the diff and the base test: check the Cause section, the subtest table, the claim that the folded subtest pinned the same rule, and the Merge danger door and blast radius for a test-only change."
---

Seed focus for a test-only change to one test in `internal/githubclient`.
The record's added entry settles that no red-first failing test is required and that production code is unchanged.
