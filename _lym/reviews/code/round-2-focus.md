---
round: 2
focus:
  - "internal/gatecli/farmroute_integration_linux_test.go, runFallbackCase, the kept-off row: does the ExpectedSeconds expectation still fail for a first record whose wall time is 0 or far from what the call took, and is any bound on it measured on the same clock as the attempt's start in farmattempt.go?"
  - "Commits of the range that fix a production bug (the bounded lock acquire in internal/lock/oslock/oslock.go#AcquireWriteWithin, and the resync debt in internal/slackengine/holder.go#payOwed): does a commit carry a `Root-Cause:` trailer for each, and does each trailer match the cause visible in the code?"
  - "lymnet/internal/filelock/filelock.go#AcquireWithin and its callers lymnet/farmlisten/run.go and lymnet/farmserve/entry.go: is a free lock taken however short the wait is, is a held lock still reported as held, and does filelock_test.go check the free-lock case?"
  - "internal/lock/lock.go#AcquireWriteLockWithin: does its doc comment state what a zero or expired wait does with a free lock, in agreement with oslock.AcquireWriteWithin?"
  - "internal/slackengine/holder_test.go, subtest ABlockedHintWriterStallsNeitherTheAckNorThePing: on an early failure, is the blocked write released before the holder is stopped?"
---

The entries name the places that round 1's fixes are expected to touch.
