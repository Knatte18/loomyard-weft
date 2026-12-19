---
round: 1
focus:
  - "internal/farmlive/support_test.go waitUntil and each of its call sites: does the watched directory receive an event for the change each condition waits on (including /proc process state, listener link state, a directory that does not exist yet or is replaced), or does the wait lean on the one-second backstop?"
  - "internal/farmlive/peerservice_integration_linux_test.go stayLinked and lymnet/peerservice/release.go roundLine: does counting three more logged weighings still prove that no push happens over the link, given where the line is logged relative to the push decision, which link and which machine's log each call site watches, and lines from an earlier process left in the shared log buffer?"
  - "lymnet/testkit/farmkit/farmkit.go awaitState, start and WaitState: are the bind-failure, listener-ended, read-error and timeout behaviours the same as before, for every caller of farmkit across packages?"
  - "Scope against the record's Goal: does any fixed sleep or poll interval that internal/farmlive's tests reach remain, in the package or in the testkit helpers they call (for example the remaining sleep in farmkit.go and the polling fallbacks), where an event could be waited on?"
  - "The record's Measure section: are the package's before and after sleep_seconds and CPU per tier stated anywhere in the change, and does any claimed improvement rest on them?"
  - "Changed tests and shared helpers: were the tests of every package that uses farmkit and the changed peerservice code run at their tiers?"
---

The diff is one commit touching the farmlive tests, the farm kit's state waits and one added debug log line in the peer service.
The entries above point at where a replaced wait could prove less than the sleep or poll it replaced.
