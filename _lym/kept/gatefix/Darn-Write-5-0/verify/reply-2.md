Fixed both listed failures; `lym gate test --gate darn-guards` and `--gate darn-write` now pass, and `lym loom lint-comments` is clean.

- `TestOverview_RealFilePassesCheck`: the `PATTERN-test-speed` entry in `PATTERN.md` was 283 characters against the 280 cap.
  I dropped "shipped" from "the shipped test-economy rules", which brings it under the cap.
- `TestTierPurity_UntaggedTestsSpawnNothing`: `internal/dobbyengine/loop_test.go` had a `time.Sleep` of at least 1s with an unresolvable duration in a tier0 file.
  I replaced the helper's duration parameter with the constant `loopLockHoldTime` (600ms), renamed the helper `releaseLoopLockAfterProbeGrace`, and updated its two callers.
  The hold still outlasts the 250ms probe grace and stays inside the 3s re-exec wait, so both callers still exercise a lock released after the probe grace.

No failure left. No unlisted failure appeared.
