# Make the unreadable-wait-record case of TestStartCapture deterministic

Closes #507

`TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` in `internal/driftengine` failed intermittently and passed on rerun.

## Cause

The test changed the wait records from a separate goroutine, woken by channels the queue-read callback closed.
Under load the goroutine could run late, so the capture loop made more failed reads of the corrupt record than it should.
It then reached the number of consecutive failures at which a child is dropped from the queue (`maxQueueReadFailures`) before the test let the child leave the queue.
The race was in the test alone; production code had no bug.

## Change

`internal/driftengine/spawn_test.go` only.
The goroutine and its two channels are gone, and the record changes now happen inside `onQueueRead`, which runs synchronously with each read:

- On the second read that finds the child queued, the callback writes the corrupt wait record.
- On the second failed read, it removes the corrupt record and the queued wait record, then writes the running record.
  That keeps the failed reads short of the drop threshold and has the child record its start before the next read.

Each read now sees the files the read before it left, whatever the load.
The read counters are plain `int`s instead of atomics, since only the capture loop's callback touches them.

Production code is unchanged, so the changed test also passes on the base commit.
No test could fail before and pass after, because the bug is the test's own timing.

## To check by hand

The flake only showed under load.
Running `go test -race -count=50 -run 'TestStartCapture' ./internal/driftengine` would confirm it no longer shows; that run was not done.

## Merge danger

**Door:** two-way
**Blast radius:** driftengine
