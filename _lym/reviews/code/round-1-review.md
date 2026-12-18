---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:15
    summary: The change description claims the test still checks that two failed reads in a row keep the child queued, but the test writes the running record on the second failed read, so a drop limit of two would pass unnoticed.
    fix: "In _lym/landing/summary.md, replace the sentence \"The test still checks that two failed reads in a row keep the child queued:\" with \"The test still checks that a failed read keeps a queued child queued:\" and leave the line after it, about a single failed read, as it stands."
---

### [LOW] Change description overstates what the fixed test checks

**Location:** `_lym/landing/summary.md:15`

**Issue:** The summary says the test still checks that two failed reads in a row keep the child queued.
In `internal/driftengine/spawn_test.go:321-330` the callback removes both records and writes the running record during the second failed read.
`awaitStart` (`internal/driftengine/spawn.go:242-244`) then returns `startRecorded` on the next loop pass, whatever the second read's queued answer was.
With `maxQueueReadFailures` at 2, the second failed read would drop the child and the test would still pass.
The test does catch a drop after one failed read: the next poll reads the still-bad record with `previous` false and trips the `!queued` assertion at `spawn_test.go:318-320`.
The summary's next line describes that case correctly, so only the opening claim is wrong.
The code comment at `spawn_test.go:313` says only that the second failed read stays short of the drop limit, which is true at the current limit of 3.

## Review notes

The test is now deterministic.
The callback runs synchronously in `queuedForSlot` (`spawn.go:294-296`) after `gateslot.ReadWaits` returns, on the goroutine that runs StartCapture.
Each file change therefore happens between two reads, in a fixed order:
two queued reads, two failed reads, then the records are removed and the running record is written before a third read can run.
No goroutine, sleep or channel handoff is left in the subtest.
The hour-long `RecordWait` never fires, and the 10s bound in `startCaptureBounded` only fails a broken run.
The plain `int` counters and the path variables are set and read on that one goroutine, so they need no synchronisation.

The neighbouring subtests and shared helpers are unchanged.
The `sync/atomic` import stays in use, and no assertion is loosened or dropped.
The diff touches only `spawn_test.go`, as the parent's added decision states.
The commit's `Root-Cause:` trailer names the test goroutine's race against the doubling queue reads.
That is the defect the diff removes.
The new comment explains why rather than what and names no other symbol.
The `two-way` door and the `driftengine` blast radius fit a test-only change.
