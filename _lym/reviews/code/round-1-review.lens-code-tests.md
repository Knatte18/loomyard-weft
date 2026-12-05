```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: name the test that pins each critical behaviour the diff adds or fixes, and flag narrow tests the diff adds.

Per critical behaviour:
- The range `85bfd4c7d..HEAD` is empty, since HEAD is `85bfd4c7d`. The diff adds and fixes nothing, so no behaviour needs a test.
- The change description cites one behaviour, the parent lock granting waiters in queue order. It is not new in the diff, and an existing test already covers it: `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` (`internal/parentlock/store_test.go:98-138`). Line 120 asserts that the later waiter is refused on the free record, and line 123 that the oldest live waiter is granted.

Narrow tests the diff adds: none, since the diff adds no tests.

Findings: none.

Tool calls: none. I created no throwaway repositories.
