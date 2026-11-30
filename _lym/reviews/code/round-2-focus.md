---
round: 2
focus:
  - "In internal/githubclient/githubclient_test.go, TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease, and internal/githubclient/transport.go requestContext (the context.AfterFunc that cancels the held context only when the caller ended with context.Canceled): settle whether removing that Canceled filter fails the tests on every run or only when a goroutine is scheduled in time, and whether any fake-clock or channel-based test of it can block, hang or pass for another reason."
  - "In the same test's subtest on a held call's client timeout running from the release: settle which wrong timeouts the assertions on the sent deadline reject, from both sides, and whether each bound holds under machine load."
  - "Settle whether the test doc comments, the commit messages of the review range (e82c09100 says a folded subtest pins the same rule as the deleted late-cancel subtest; 052d388ba carries a Loosened-Check trailer for that removal) and the claims in _lym/landing/summary.md match what the tests in the diff check."
---
