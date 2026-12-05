```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **`heldTickets` probes a ticket with a shared lock, so a concurrent probe is not counted as a waiter.** This fixes the recorded `Waiters()` failure. `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` (`internal/gateslot/priority_test.go:139-157`) pins it. It holds a shared lock on the crashed ticket for the whole test. Under the old exclusive probe, the crashed `2-1-1` ticket counts as held, and the `len(waiters) == 1` wait at line 151 never comes true. Pinned.
2. **`lockIsHeld` probes slots and the drain lock with a shared lock.** No test holds a shared probe on a slot or drain lock while asserting `Holders`, `Draining`, `Inherited` or the acquire paths, so reverting `pool.go:485` to `TryAcquireWriteLock` fails no test. The recorded failures were ticket-only (summary.md), so the slot and drain probes did not break before. They do not guard data or run state either, since a false "held" only makes an acquirer wait one more poll. Under this lens that gap is not a finding.
3. **`heldTickets` removes a ticket file its own lock recreated, at once instead of after `staleTicketAge`.** This broke before: the summary says the recorded failures left a `0-<pid>-<n>.lock` file behind with no description beside it. No test would catch this behaviour breaking. The race window between the listing, the `Stat` and the `TryAcquireReadLock` has no seam, so a test can only hit it by chance. The final queue-files assertion in `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` (`priority_test.go:188-198`) catches a leftover only when the race happens. Finding F1.
4. **`TestAcquireWithin` checks that the given-up call made exactly one acquire call, read after that call has returned.** The test is itself the fix, and it pins its own behaviour (`internal/kwinplace/runner_test.go:595-625`). It is not a narrow duplicate: it replaces the old assertion in the same test.

**Narrow tests the diff adds:** none. The diff adds no new test function; both changes extend existing tests.

**Findings**

- **F1 — LOW, `design`, `internal/gateslot/priority.go:224-232`.** The behaviour that removes a recreated ticket at once broke before but has no test that would fail if it broke. Today the leftover file only shows when the race happens to fire during `priority_test.go:188-198`. Evidence: `priority.go:209-231` (stat, lock, stat again, `SameFile`) has no injectable step between the listing and the lock, and no test in `priority_test.go:1-200` drives a ticket that is dropped between the listing and the probe. The cost is an empty ticket left for up to a minute: no data loss or corrupted record. That cost justifies LOW, not MEDIUM. If no cheap seam exists, the fixer may record "No test seam".

Tool calls: none. Throwaway repositories created: none.
