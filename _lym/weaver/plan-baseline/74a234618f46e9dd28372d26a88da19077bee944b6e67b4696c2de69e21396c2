# Card 23 — slackengine-rig

**Create:**
- `internal/slackengine/rig_test.go`

**Move:**
- `internal/slackengine_test#fakeClock`
- `internal/slackengine_test#newFakeClock`
- `internal/slackengine_test#fakeMailbox`
- `internal/slackengine_test#fakeSlack`
- `internal/slackengine_test#newFakeSlack`
- `internal/slackengine_test#fakeHub`
- `internal/slackengine_test#newGeometry`
- `internal/slackengine_test#harness`
- `internal/slackengine_test#newBareHarness`
- `internal/slackengine_test#newHarness`
- `internal/slackengine_test#manualClock`
- `internal/slackengine_test#newManualClock`
- `internal/slackengine_test#fakeSocket`
- `internal/slackengine_test#fakeDialer`
- `internal/slackengine_test#fakeLive`

**Edit:**
- `internal/slackengine_test#newOutboundHarness`
- `internal/slackengine_test#newBridgeRun`
- `internal/slackengine_test#newReceiveRun`
- `internal/slackengine_test#newResyncRun`
- `internal/slackengine_test#newKeeperHarness`
- `internal/slackengine_test#newRelayRun`
- `internal/slackengine_test#newEnsureHarness`
- `internal/slackengine_test#newHolderRig`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** D4's one shared rig for `internal/slackengine`, replacing the per-loop harnesses.
`internal/slackengine/rig_test.go`, package `slackengine_test`, untagged: it holds support only, no test.
Move into it, unchanged, the Slack stand-ins `fakeClock`, `fakeMailbox`, `fakeSlack` and `fakeHub` with their constructors, `newGeometry`, and the `harness` type with `newBareHarness` and `newHarness`, all from `inbound_test.go`,
and the holder's stand-ins `manualClock` with `newManualClock`, `fakeDialer`, `fakeSocket` and `fakeLive` from `holder_test.go`, so the relay and holder flows share one set.
The stand-ins' methods move with their types, from the same files; the stand-ins carry over with no new answer content (D4).
Each per-loop harness then becomes a builder over the one `harness`: the outbound, bridge sender, bridge reader and resync, keeper, relay, starter and holder harnesses each build their loop's object from the rig's stand-ins.
Each loop's top-level test (`TestInboundRead`, `TestOutboundRead`, `TestBridgeReceive`, `TestBridgeSend`, `TestSocketHolder`, `TestChannelKeeper`, `TestRunRelay`) is then its loop's flow over the shared rig (D5).
Every test keeps passing unchanged; no test is deleted here, and no production code changes.

**ImpactSummary:** Test-only in `internal/slackengine`'s external test package: the stand-ins and the base harness move into one rig file and eight per-loop builders build on it; no production code changes.
