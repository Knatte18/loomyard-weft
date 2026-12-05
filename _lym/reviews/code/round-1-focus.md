---
round: 1
focus:
  - "internal/gateslot/priority.go heldTickets: settle whether the Stat-then-TryAcquireReadLock-then-Stat SameFile check can remove a ticket a live waiter just created or holds, and whether a ticket recreated by the probe is always removed together with its waiter description."
  - "internal/gateslot/priority.go heldTickets: settle whether a shared probe lock still sees a waiter's exclusive lock as held on every supported platform, and whether lock.TryAcquireReadLock creates the file the way the recreated-file comment says."
  - "internal/gateslot/pool.go lockIsHeld: settle whether switching slot and drain-lock probes to a shared lock changes what a holder's lock means for callers (Inherited, slot and drain acquisition), including a holder that itself takes a shared lock."
  - "internal/gateslot/priority_test.go TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld: settle whether the held shared probe lock reproduces the old failure, so the test fails against the exclusive probe, and whether the new lock import and cleanup leave other assertions in the test valid."
  - "internal/kwinplace/runner_test.go TestAcquireWithin: settle whether moving the call-count read behind the givenUpReturned channel keeps the count-of-1 assertion as strong as before, whether the wait can hang if the acquire goroutine never starts, and whether the Loosened-Check and Root-Cause trailers name the measured cause and the defect the diff touches."
  - "Commit messages and doc comments in internal/gateslot (doc.go, pool.go, priority.go): settle whether each claim matches the diff and the surrounding code."
---

The record's goal asks for two flaky tests to hold on the first run under load.
The diff changes gateslot production code (probe lock mode, recreated-ticket removal) and two tests, so the production change carries the most risk.
