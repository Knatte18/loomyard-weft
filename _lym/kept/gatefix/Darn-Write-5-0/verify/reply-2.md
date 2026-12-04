Fixed: `TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot/a_tier_that_outlives_timeout_min_is_killed_with_the_timeout_line`.

The test's 500ms tier timeout killed the stand-in before it appended its tier record, during a loaded tier1 run (`-p=4 -parallel=12`).
The test now sets the helper's unit to 3s; no assertion changed.
The commit carries a `Loosened-Check` line for the lengthened timeout.

`lym gate test --gate darn-write` then passed: tier1 failed 0, guard tier0 failed 0.
Nothing left unfixed.
