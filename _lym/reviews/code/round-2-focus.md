---
round: 2
focus:
  - "internal/hubreconcile/beamdefaults.go moveBeamDefaultsToPrime and its tests in ensure_integration_test.go: does a test fail if the shell stops skipping the move commit for a prime with a merge record in progress?"
  - "internal/hubreconcile/walk.go carryMovedRunSettings and the walk's use of its result: does a walk-level test fail if a failed run_settings carry no longer leaves the build stamp stale?"
  - "internal/hubreconcile/ensure_integration_test.go: does any test cover an unpushed hub-wide _lym/config commit being replayed over a moved upstream, and the walk's stamp going stale on a same-file upstream change?"
  - "Test assertions that exist at the review base and are dropped or narrowed in internal/hubreconcile tests: for each, does another test hold it, or does a Loosened-Check: trailer in the range name it with a measured cause?"
---

Review the whole range as usual; these entries mark where the prior round's fixes land.
