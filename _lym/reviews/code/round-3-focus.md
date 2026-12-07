---
round: 3
focus:
  - "`TargetRefused` (internal/runpusher/targetreads.go) and `parentPushState` (internal/loomcli/landingdeps.go): does the record's ruling on beam pairs hold, so that no beam pair's pusher ends on a not_fast_forward, rewound or gone refusal while a landing still sees a beam parent's refusal of every class? Check that the tests, pattern/PATTERN-pair-remote.md, internal/runpusher/doc.go, internal/runpusher/start.go and _lym/landing/summary.md agree."
  - "`guard` (internal/loomcli/prepush.go): does a non-pusher check whose verdict names sides to rescue stop its push without pausing the run, as the record's ruling asks, and do its callers in internal/loomcli/landingdeps.go handle that stop? Check that TestPrePushCheckGuard, internal/loomcli/doc.go, pattern/PATTERN-owner-machine.md and _lym/landing/summary.md agree."
  - "The doc comment of `exemptPusherFromPauseGate` (internal/loomcli/pusher.go) and the design decisions of _lym/landing/summary.md: do both name the hibernate trade-off, that a push started between hibernate's confirmation and the suspend may be cut and is retried after wake?"
---
