---
round: 2
focus:
  - "internal/gateslot/priority.go `heldTickets`: after the shared probe lock, does the check that tells a recreated ticket from the listed one still work when the filesystem reuses the freed inode number (ext4) and on Windows, and does it never remove a live waiter's ticket, whose file is created once and not written afterwards?"
  - "internal/gateslot/priority.go doc comments and `_lym/landing/summary.md` Gate slot probes section: does each claim about when a recreated ticket is removed, and on which platforms, match what the code now checks?"
  - "internal/kwinplace/runner_test.go `TestAcquireWithin`: is the wait for the given-up call bounded, does a second call to the acquire function report a count failure instead of panicking or hanging, and does the test still fail when `acquireWithin` calls acquire an extra time or never?"
  - "internal/gateslot tests for the probe: if the removal of a ticket the probe's own lock recreated is a behaviour that broke before, is a test or a recorded no-seam decision in place that would catch its break?"
---

Targets the round after a BLOCKING correctness finding in the recreated-ticket check, plus the test-bound and test-coverage follow-ups.
