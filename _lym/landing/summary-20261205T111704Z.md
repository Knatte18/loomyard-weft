# The parent lock already grants in queue order: no change

This change is empty.
The reported fault was that the parent lock granted a later waiter before the first.
The logs of the incident show that the lock granted in queue order, so there is nothing to fix.

## Evidence

On 2026-12-04, two runs waited for the lock on `main` while `intake-real-issue-filter` held it.
Their archived logs give this order:

- 13:35:07.080: `farm-compiler-crash-as-failure` logs `waiting for the parent lock`, holder `intake-real-issue-filter`.
- 13:40:53.746: `farm-skip-selftest-fallback` logs `waiting for the parent lock`, same holder.
- 13:40:56.430: the holder releases.
  `farm-skip-selftest-fallback` then finds the lock free but not its turn, and logs `holder=""`.
- 13:40:56.433: `farm-compiler-crash-as-failure` logs `the parent lock wait ended`, `granted=true waited=5m49s`.
  That is one wait with no break, from 13:35:07.
- 13:47:37.680: `farm-skip-selftest-fallback` is granted the lock next, after the first run released it.

The run that queued first was granted first.
The earlier report took `farm-compiler-crash-as-failure`'s grant time, 13:40:56, for the time it queued.
What the incident cost was a missed landing batch, which commit `6c5160b93` already fixed.

## Design decisions

- No code changes and no test is added.
  `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` in `internal/parentlock/store_test.go` already queues waiters behind a holder.
  It checks that the later waiter is refused on the free lock while the first is granted.

## Merge danger

**Door:** two-way
**Blast radius:** none
