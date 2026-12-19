---
round: 3
focus:
  - "D9 in _lym/discussion/decision-record.md (the loop lock-wait change in internal/dobbyengine): for each kept lock step (release by a re-exec, a record with this pid gaining ticks, the rewrite, the fresh-start refusal), which way can the step pass or fail wrongly when a goroutine runs late, and does the record bound each? The lock wait is lock.AcquireWriteLockWithin in internal/lock/oslock/oslock.go."
  - "The D9 acceptance criterion and D9 Rationale in _lym/discussion/decision-record.md: do the cap on set lock waits, the step timings and the statement of what counts as tier0 sleep time (pattern/PATTERN-test-speed.md) agree with one another and with the subtests in internal/dobbyengine/loop_test.go?"
---
