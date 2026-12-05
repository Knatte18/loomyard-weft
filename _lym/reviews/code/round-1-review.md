---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/priority.go:226
    summary: The os.SameFile check misses a recreated ticket on ext4, where the new file reuses the freed inode number, and on Windows, so the recreated ticket is not removed at once as the doc comment and summary claim.
    fix: "In heldTickets, count the file as recreated when its modification time differs too: `recreated := err == nil && (!os.SameFile(listed, locked) || !locked.ModTime().Equal(listed.ModTime()))`. The ticket file is never written after it is created, and flock opens it read-only, so a live ticket's mtime does not change between the two stats. Update the comment above that line (priority.go:224) to say a file other than the listed one, or one with a newer modification time, is the probe's own. Drop the Windows sentence from _lym/landing/summary.md's Gate slot probes section, since Windows fills ModTime at Stat time and the check then covers it. Unverified: a recreation within the same kernel timestamp tick as the dropped ticket's creation still matches both checks; that needs a ticket that lived under one tick, at least a poll shorter than the tick. Unverified alternative that closes the gap fully: a shared try-lock in internal/lock that does not create the file, which needs gofrs/flock v0.12's flock.SetFlag option in place of the pinned v0.8.1."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/runner_test.go:597
    summary: TestAcquireWithin waits on givenUpReturned with no bound, so a regression that never calls acquire hangs the test, and a second acquire call panics on closing a closed channel.
    fix: "In TestAcquireWithin, make givenUpReturned a buffered channel, `make(chan struct{}, 2)`, and have givenUp signal with `defer func() { givenUpReturned <- struct{}{} }()` instead of closing it. Replace the bare `<-givenUpReturned` at line 622 with `select { case <-givenUpReturned: case <-time.After(time.Minute): t.Fatal(\"acquireWithin() over a held lock never returned from its acquire call\") }`. Unverified: that the count assertion still fails once acquireWithin calls acquire twice, since the second call may run after the count is read."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-tests
    location: internal/gateslot/priority.go:224
    summary: Removing a ticket the probe's own lock recreated fixes a failure that broke the landing gate, and no test would fail if it broke, since the window between the listing and the lock has no seam.
    fix: "Two choices for the run's parent: build a seam between heldTickets' listing stat and its lock so a test can drop a ticket in that window and assert it is gone once heldTickets returns; or record a `No test seam` entry naming the recreated-ticket removal in heldTickets, accepting that only the final queue-files assertion of TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld catches it, and only when the race fires."
---

### [BLOCKING] The recreated-ticket check misses an inode the filesystem reuses

**Location:** `internal/gateslot/priority.go:226`

**Issue:** `dropTicket` unlinks the ticket and then releases its lock, closing the last descriptor and freeing the inode.
A probe whose shared lock then opens the path with `O_CREATE` gets a new file.
On ext4 that new file takes the freed inode number: a check on this worktree's ext4 filesystem, creating, unlinking, closing and recreating a file, printed the same inode number on five of five runs.
`os.SameFile` compares device and inode only, so it reports the same file and the recreated ticket stays until `staleTicketAge`.
On Windows `os.SameFile` loads both file IDs from the current path at comparison time, so it never reports a difference.
The doc comment at `priority.go:189` says such a file "is removed at once", which holds only on a filesystem that does not reuse inode numbers at once, such as tmpfs.
When a test's temp directory sits on ext4, the leftover file can still trip the final queue-files assertion of `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`, the flake the task asks to remove.

### [LOW] TestAcquireWithin's wait has no bound and its close can panic

**Location:** `internal/kwinplace/runner_test.go:597`

**Issue:** `<-givenUpReturned` at line 622 blocks until the go test timeout if `acquireWithin` regresses to never calling acquire, where the old assertion failed with a count of 0.
`defer close(givenUpReturned)` panics when acquire is called a second time, crashing the test binary in place of reporting the count.
Both turn a clear count failure into a hang or a crash.

### [LOW] The recreated-ticket removal has no test that pins it

**Location:** `internal/gateslot/priority.go:224`

**Issue:** The leftover recreated ticket failed the landing gate before this change, so its removal is a behaviour that broke before.
No step between `heldTickets`' listing stat and its `TryAcquireReadLock` can be driven from a test, so no test drops a ticket in that window.
Only the final queue-files assertion of `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` catches a regression, and only when the race fires during it.

## Focus outcomes

- `heldTickets` Stat, lock, Stat: a live waiter's ticket is never removed, since a ticket name is unique to its process and sequence and a fresh ticket the waiter has not yet locked keeps its inode and age. A recreated file's description is removed with it. The detection itself fails on ext4 and Windows (F1).
- Shared probe lock: Linux `flock` and Windows `LockFileEx` both refuse a shared lock while an exclusive one is held, and gofrs/flock v0.8.1's `setFh` opens with `O_CREATE|O_RDONLY` for both lock kinds, so the recreated-file comment is accurate.
- `lockIsHeld`: every slot, drain and ticket holder takes an exclusive lock, and nothing takes a shared lock on those files, so `Holders`, `Draining`, `Inherited` and the acquire paths keep their meaning.
- The held shared probe in `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` makes the old exclusive probe count the crashed ticket as held, so the `len(waiters) == 1` wait never comes true on the old code; the final queue-files assertion still holds, since the crashed ticket is fresh and unchanged.
- `TestAcquireWithin`: the count of 1 still catches extra calls, and the wait cannot hang while acquire is called, since the lock is free after `got.Release()`. The `Root-Cause:` trailer names the test defect the diff changes, and the `Loosened-Check:` trailer names a measured cause, the recorded count of 0. The unbounded wait under a regression is F2.
- Commit messages and the doc comments in `doc.go`, `pool.go` and `priority.go` match the diff, except the "removed at once" claim F1 covers.
