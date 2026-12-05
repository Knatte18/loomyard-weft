# gateslot: probe tickets with a shared lock; bound kwinplace test wait

`TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` (`internal/gateslot`) and `TestAcquireWithin` (`internal/kwinplace`) failed on a first run under load and passed on a second run of the same head.
Both are changed to remove the timing dependence identified in each; no repeated first-run result was measured.

## gateslot: concurrent probes read each other as waiters

`lockIsHeld` and `heldTickets` probed with an exclusive lock.
Two concurrent probes of one ticket, slot or drain lock therefore refused each other, and each read the other as a waiter or holder.
Both now probe with a shared lock, which only a holder's exclusive lock refuses, and release it at once.
`doc.go` states the rule.

Taking a lock creates the file when it is gone, so a probe of a ticket whose waiter dropped it between the directory listing and the lock recreated an empty ticket.
`heldTickets` now stats the ticket at listing time and again once it holds the lock.
A file that is not the listed one, or whose modification time differs, is the probe's own creation and is removed at once with its description.
The modification time is compared as well as the file identity because ext4 reuses a freed inode number, and a ticket is never written after creation, so a live ticket's modification time does not change.
The existing removal of tickets older than `staleTicketAge` now reads the listing-time stat.

`TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` now holds a shared probe lock on the crashed waiter's ticket throughout, so it pins that a concurrent probe describes no waiter.

## kwinplace: `TestAcquireWithin` counted the given-up call too early

The test read the acquire-call count right after `acquireWithin` gave up.
Under load the bound can pass before the call starts, so the count was read before the call had run.
The test now counts the given-up call through its own acquire function and waits, bounded to a minute, for that call to return before it asserts exactly one call.
Only the test changes.

## Design decisions

- No test drives the removal of a recreated ticket in `heldTickets`.
  The window between the stat and the lock has no seam, and adding a test-only hook to the probe path for one race is not worth it.
  Only the final queue-files assertion of `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` catches a regression there, and only when the race fires.

## To check by hand

- The recreated-ticket detection in `heldTickets` (`internal/gateslot/priority.go`):
  check that the identity and modification-time comparison cannot remove a live waiter's ticket.
- The two named tests were not rerun under load, so no repeated first-run result was measured.

## Merge danger

**Door:** two-way
**Blast radius:** gateslot
