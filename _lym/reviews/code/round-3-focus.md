---
round: 3
focus:
  - "Mixed-binary lock order on the board: `internal/fabricengine/bolt.go#pullLocked` takes `lym-push.lock` and then `board.lock`, while a build at the review base takes `board.lock` and then waits on `lym-push.lock` in `Bolt.pullFirst` and `retryBoltPush`. The parent ruled this in scope. Settle whether an old and a new process can still each hold one lock and wait forever on the other and, if the diff instead accepts that window, whether `_lym/landing/summary.md`'s Merge danger section names it with a blast radius that covers it."
  - "The same question on the weft: `internal/fabricengine/pull.go#lockWeftForReplay` takes the push lock (through `holdPushLock`) and then `weft.write.lock`, while a build at the review base takes them in the opposite order. Settle whether such a pair can still hang."
  - "If the diff adds a try-and-release wait for either lock pair: settle whether it holds neither lock between tries, stays admitted through the pause gate, releases every lock on each failure path, backs off and wakes at most once a second, takes the cap `PATTERN-daemon-wakeups` requires for its kind of wait, and has a test that fails on the unbounded wait."
---
