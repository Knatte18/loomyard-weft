# Make the unreadable-wait-record StartCapture test deterministic

Closes #507

`TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` in `internal/driftengine` failed now and then on a loaded machine.
It changed the gate wait records from a goroutine that the read callback woke through channels.
Each read waits twice as long as the read before it.
So that goroutine had one wait, a few milliseconds, to remove the bad record after the second failed read.
When it ran late, a third failed read dropped the child from the queue, which `maxQueueReadFailures` sets as the limit.
The poll after that read the still-bad record with no queued answer to keep and reported the child as not queued.
That broke the test's assertion that a failed read keeps a queued child queued.

The read callback now writes the bad record and removes both records itself.
It runs in the capture start's own goroutine, so each read sees the files the read before it left, whatever the load.
The test still checks that two failed reads in a row keep the child queued:
if a single failed read dropped the child, the next read would be a poll of the still-bad record and fail the same assertion.

## Design decisions

- Production code is unchanged.
  The fault was in the test's timing, and `awaitStart`'s handling of failed reads works as its doc comment says.
- The case passed when run once on the unchanged code, which an intermittent failure leads you to expect.
  The race is in the test as it stands, so the fix applies there.
- This fixes a test, so the changed test passes on the code before the fix too.
  No test can show it failing first.

## Merge danger

**Door:** two-way
**Blast radius:** driftengine
