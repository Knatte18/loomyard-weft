---
round: 1
focus:
  - "internal/runplan/verifyparse.go, ParseVerifyRun: an ok or no-test-files line no longer resets packageBlock. Which state (tests, summarized, crashed) can now carry from a passing package into a later failing package's identities or kinds? Check the new comment's claim that a passing package prints no column-0 FAIL header or bare FAIL line against what passing test binaries can write to the gate log, including column-0 panic: and fatal error: lines."
  - "ParseVerifyRun with two failing packages interleaved: what do addHeader's dedupe by test name, its has(parent) check and the shared summarized and crashed flags do when headers of both packages share one block? Settle whether the change makes any case lose or misattribute an identity that the base code reported correctly."
  - "The Goal's second note: does the fix hold for the output `lym gate test` writes (see internal/gatecli, its rendering of test events), in the header order and indentation the quoted log shows, where a subtest header precedes its parent's? Does the new TestParseVerifyFailures row in internal/websterengine/verifyparse_test.go reproduce that shape?"
  - "Other readers of the same output that may assume one package's lines are contiguous: outputAboveHeader and failuresSection in internal/loomshed/verifygate.go, and the package identity's Tail now that blockStart still moves on ok lines. Does a failure the parser now names still get its own failure message, or another package's lines?"
  - "internal/websterengine/batchfail_helper_test.go: do TestFailBatch and every other user of failBatchFixture still check what their names and comments say, and does no path in failBatch reach git or the test's working directory when the tree has no .git?"
  - "_lym/landing/summary.md: check each claim against the diff and code, including the 'Two test-side defects' wording, and the Merge danger blast radius against every caller of ParseVerifyRun and ParseVerifyFailures."
---

Seed focus for round 1, drawn from the amended board entry, the review range's commits and the callers of the changed parser.
The entries name questions to settle and carry no verdict.
