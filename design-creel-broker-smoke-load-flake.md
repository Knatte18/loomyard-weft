# Broker smoke test fails under heavy load on its 3 s keep-warm cap

`creel-broker-smoke-load-flake` · Task · bug, creel, testkit · starting · Worktree-Create

Depends on: [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md)

## Seen

`internal/creelcli`'s `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` failed on Neve
during a whole-tree tier2 call at `-p=8` under a load average of 83
(`docs/research/neve-gate-parallelism-bench.md`).
The failure was a creel socket answer that missed `brokerKeepWarmCap`, 3 s, in `internal/creelcli/smoke_broker_test.go`.

## Idea

Make the test's pass independent of machine load without a longer wait:
wait on the broker's answer as an event rather than racing it against the 3 s cap,
or move the steps that must end on the host's answer onto `brokerLoadedCap`, as the file already does for other roles.
The test must still pass under the load of a full `-p` gate.
