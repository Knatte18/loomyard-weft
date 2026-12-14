---
round: 1
focus:
  - "Throttle coverage (internal/gatecli farmroute.go, farmattempt.go, farmchoice.go): does every run this machine sends a throttled farm machine get one slot and a parallel of 2, including budget re-runs, moved waits and any farm path outside placeTier, and what happens when the throttle starts or ends while a call is already waiting or running?"
  - "Throttle identity: throttleOf takes the first active throttle among all machines that list the hub, while the run goes to the machine the listener's view names. Can these be different machines, and do the on/off verbs, the bar and the placement agree when a hub is listed under more than one?"
  - "The one-slot lock (holdThrottleSlot, requestFarmLease, throttledLease): settle how it is released on cancel, move and follow-up-lease paths, how it interacts with queue priority, the choice weighing's Slots override and the expected wait, and whether a lock-polling wait is visible to the user and to other waiters."
  - "Command form against the Goal: the Goal says the bare `lym gate farm throttle` prints the state, and a later commit moved that to a `status` leaf. Check the reason given against the repository's CLI rules, and that docs, help text and messages all match the form that landed."
  - "Status bar click (composeFarmClickCommand, farmFieldFormat, runFarmThrottleSet): does the click run the right leaf on the right machine when the field is stale or expired, its text contains other words, or the run directory is outside the hub, and is the bar refreshed after terminal as well as click changes?"
  - "Bar field against the Goal and docs: a hub with no paired machine draws no field, and the watchdog now computes FarmBarLine on each push. Check what it reads and costs per tick, what connected means here, and that both docs the Goal names are updated."
  - "Tests: does the new and edited test code cover placement under a throttle, the slot lock and the click line, and do the edited reedengine expectations and the daemon-wakeups entry still check what they claim?"
---

Seed for round 1, set from the decision record's Goal, the commit messages and a read of the non-test diff.
The entries are questions to settle, not findings.
