# Fix the gate slot probe races and the TestAcquireWithin timing flake

`internal/gateslot TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` and `internal/kwinplace TestAcquireWithin` failed under load and passed when run again.
The gateslot failures come from two races in the pool's own code.
The kwinplace failure is a timing assumption in the test.

## Gate slot probes

The pool learns whether a queue ticket, a slot or the drain lock is held by trying its lock and releasing it at once.
That probe took the exclusive lock, so two probes running together each found the other's lock and counted the file as held.
`Pool.Waiters` then listed a crashed waiter's ticket as a live waiter.
For one poll, a waiter could also count that ticket as outranking it.
The recorded failures show both: a `Waiters()` result holding the crashed `2-1-1` ticket, with `PID:1` and a zero `Started`.

A probe now takes a shared lock.
Every waiter and slot holder takes the exclusive lock, which refuses a shared one, so a probe still sees every real holder.
Two shared locks do not refuse each other, so probes no longer see each other.
`lockIsHeld` and `heldTickets` both changed, which covers the slot, drain-lock and ticket probes.

Taking a lock creates its file when the file is missing.
When a waiter dropped its ticket between a probe's directory listing and its lock, the probe created the ticket file again as an empty, unheld file.
The file stayed until it was a minute old.
The recorded failures show this as a leftover `0-<pid>-<n>.lock` with no description beside it.
`heldTickets` now stats each ticket before locking it and again after.
When the locked file is not the listed one, the probe created it, and it removes the file while still holding its lock.
A ticket name is unique to its process and sequence, so no waiter can be locking that name again.
On Windows, `os.SameFile` compares the files as they are at the time of the comparison, so there the leftover file is still removed only once it is a minute old, as before.

`TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` now holds a shared lock on the crashed waiter's ticket for the whole test, as a concurrent probe would.
On the previous code that lock makes the crashed ticket read as held, and the test fails at its first assertion.

## TestAcquireWithin

`acquireWithin` starts its acquire in a goroutine and gives up once its bound passes.
The test gave it a 20ms bound over a held lock and expected one acquire call when it returned.
Under load the bound passed before the goroutine ran, and the recorded failures read `after 0 calls`.
The test now waits for that given-up call to return, after the lock is released, and then checks that it made exactly one call.
The commit records this change with a `Loosened-Check` trailer.
The production function is unchanged.

## Design decisions

- **Shared-lock probes instead of longer retries.**
  Retrying the probe would only make the race less likely.
  With a shared lock, one probe can no longer block another.
- **Recreated-file check instead of a lock that does not create its file.**
  The pinned `gofrs/flock` v0.8.1 always opens with `O_CREATE`.
  Comparing the listed file with the locked one fixes the race without changing the dependency.

## Merge danger

**Door:** two-way
**Blast radius:** gateslot
