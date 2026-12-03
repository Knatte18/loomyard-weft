---
round: 1
focus:
  - "internal/shuttleengine/run.go `start` and `waitForAccountRoom`: does every fresh-launch path reach the wait, and is a resume, a retry or a gated start never held or held twice? Does a launch stopped by cancel or shutdown during the sleep exit, rather than loop forever?"
  - "internal/shuttleengine/claudeengine/launchroom.go `ReserveLaunchRoom`: when the first ask is admitted and the reservation is later not taken by Prepare, or an admitted ask repeats, does a reservation leak or double-count? Does the `holdsPending` early return match the admit-at-once claim for a run's start reservation?"
  - "launchroom.go wait bookkeeping: `withLaunchWait` and `launchWaits` against `launchWaitLapse` versus the ceiling of the ask interval in accountroom.go; `Since` preserved across asks, dropped on admission, and the ledger's `LaunchWaits` pruned or kept bounded when a launch stops asking."
  - "accountreserve.go `admitAndReserve` extraction from `ReserveAccount`: is the behaviour of dobby's run-start reservation unchanged (kind and model now from `session`, hub and worktree now from `c.worktree`, early returns and the ledger returned on refusal)?"
  - "Decision record Goal: a later fresh auto launch in a run is held while no account admits it, and the wait shows in the account overview beside dobby's 'waits on account room'. Check internal/battencli/overviewaccounts.go and docs/reference/claude-accounts.md for that outcome, and that the docs and pattern/PATTERN-daemon-wakeups.md changes describe the behaviour the code has."
  - "Tests (accountroom_test.go, launchroom_test.go): per the test-economy rule, flag duplicates, tautologies and per-helper tests; check that the backoff and the wait-then-admit path are covered by an independent expected value."
---

Seed focus from the committed diff over `3a2f0a4..HEAD`.
The decision record holds only the Goal, so the board entry is the measuring stick.
