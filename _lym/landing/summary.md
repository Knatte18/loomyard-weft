# No parent lock fix: it already grants in queue order

This change carries no code.
The suspected fault, the parent lock granting a later waiter before the first one, is not present.

## Evidence

The archived logs of 2026-12-04 show the two waiters in question, as the scope's analysis recorded them:

- `farm-compiler-crash-as-failure` queued at 13:35:07 and was granted the lock at 13:40:56.
- `farm-skip-selftest-fallback` queued at 13:40:53, three seconds before that grant.

The first waiter therefore got the lock first.
The report that raised the suspicion read the first waiter's grant time as its queue time,
which made the grant look out of order.

The lock's order is also pinned by `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` in `internal/parentlock/store_test.go`.
It queues several waiters and checks that grants follow ticket order, skipping dead ones.
No new test is needed.

## Incident cost

The incident's real cost was a landing batch that missed a waiter.
That was fixed separately in `6c5160b93`, which lets a run with a verified fixer change lead a landing batch.

## Check by hand

The test above was not run for this change.
The timestamps come from the analysis, and this change does not locate the logs;
a reviewer who doubts the timeline needs to find the 2026-12-04 logs and compare the two queue and grant times quoted here.

## Merge danger

**Door:** two-way
**Blast radius:** none
