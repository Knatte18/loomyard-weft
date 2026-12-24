All four listed failures are fixed, but `lym gate test --gate darn-write` still fails on two tests the report does not list.
`lym gate test --tier tier1 ./internal/gatecli ./internal/peercli` passes: 1473 passed, 0 failed, 2 skipped.

## Fixed

Only test files changed, in two `fix:` commits.

- `TestPeerVerbs` (key lines): the test was stale, since only a peer admitted over SSH now has a key line.
  It now checks that an own-user link writes none, and that an admission writes one which forget, block and leave remove.
  An admitted peer keeps its line when it says it serves as a farm user.
- `TestListener/AFarmThatNamesNoPeerIsRefused…`: the refusal no longer names `lym gate farm start`.
  The case is renamed and matches on the newer-release way forward.
- `TestFarmPair` and `TestFarmListenAuthenticatesTheFarm`: the farm socket path passed 108 bytes, so both use the short hub.
  `TestFarmPair` then failed at its last step, where `own-peer` had lost its SSH destination and `farm-peer` was therefore chosen.
  The destination is back.

The first commit has two `Loosened-Check:` trailers for the changed assertions.

## Left, not in the report and not caused by these edits

- `lymnet/farmserve` `TestRunSession/ASocketPathPastTheLimitIsRecordedAndTheFarmStillHeld` (tier1).
  The listener now returns an error when it cannot bind `farms.sock`, so with a hub path past the limit it never serves.
  The case expects it to record the gate call socket's cause and still hold the farm.
- `internal/testkit` `TestEnforcement_TestkitInvariant` (guard tier0): `internal/testkit/lymbin/farm_linux.go` imports `lymnet/testkit/farmkit`.

## Not covered by these runs

- The farm skipped tests for a missing program or host capability, and the darn-write run says some of them ran nowhere.
- The darn-write run does not call `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`,
  `TestFarmWorktreeFlowsOnOneLiveFarm` or `TestPeerLinkFlows`.
