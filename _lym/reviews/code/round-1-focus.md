---
round: 1
focus:
  - "internal/gatecli (detachfront.go, detachrun.go, detachspans.go): can detach run directories be pruned, replaced or rewritten while a shuttle run is waiting? Settle what that does to the excluded total that observePause applies as a delta to run.deadline."
  - "internal/gatecli/detachspans.go: does the span from request write to exit write or lease deadline match the time the session was blocked? Check a call its caller stopped polling, a lease renewed between polls, a run joined or re-polled by a later call, a runner that died without an exit, and how long a stuck or repeated call can keep the deadline moving."
  - "Which gate waits does an agent session make that leave no detach record (--wait, uncapped calls, card-verify, queueing for a slot)? Judge each against the board entry's ask to leave out time spent waiting on a running gate call."
  - "internal/loomcli and internal/webstercli wiring: enumerate every shuttleengine.Runner construction and every path that starts or attaches an agent session able to make long gate calls, and settle whether each one gets the reader."
  - "Strand and directory matching: do the name in detachRequest.Strand and RunState.StrandName always agree, and does CallWaitsIn read the same wait directory the front writes to, for each wired runner? Include forked implementers and calls made from another cwd."
  - "internal/shuttleengine/gatewaits.go and wait.go: check the locking, the cost of reading the detach directory on every wait tick, and the run's createdAt window across Attach."
  - "_lym/landing/summary.md: check its claims against the diff, including the Merge danger door and blast radius given the new request.json field and the changed deadline behaviour."
---
