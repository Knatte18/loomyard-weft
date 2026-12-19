# Card 10 — farm-tier1-flows

**Create:**
- `plan:internal/gatecli#TestPeerLinkFlows` -> `func TestPeerLinkFlows(t *testing.T)`

**Edit:**
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#peerLink.stayWithNoFarm`
- `internal/gatecli#fallbackCases`
- `internal/gatecli#TestFarmPair`

**Delete:**
- `internal/gatecli#TestPeerLinkDecidesWhichRunsReachAFarm`
- `internal/gatecli#TestAnOwnUserRunnerTakesRunsOverThePeerLink`

**Move:**
- `internal/gatecli#requireSubordinateIDs`
- `internal/gatecli#linkRunnerName`
- `internal/gatecli#linkSenderSSH`
- `internal/gatecli#linkHubsRecheck`

**Uses:**
- `internal/gatecli#peerCause`
- `internal/gatecli#newFarmRig`

**Intent:** Cut the farm `tier1` tests to the flows D4 keeps, with the `tier0` rows D2 asks for first. `lymnet/` changes not at all.

- **`TestFarmBar` rows, `tier0`.**
  A new row copies the `PeerSSHUnmatched` row's other fields with peer `farmcore.PeerChoice{Bar: farmcore.PeerUnlisted, Unapproved: []string{"rig-a", "rig-b"}}`
  and want `holds:gate.farm.peers names rig-a, rig-b, which this machine approves no peer of`.
  Show it fails once `peerCause` drops `choice.Unapproved` from that cause, then restore `peerCause`.
  The `PeerSSHUnmatched` row's want widens to `holds:matches 2 of the peers this machine approves by user, host and port, and gate.farm.peers is unset`.
  Both add under 0.01 s to one `tier0` run.
- **`stayWithNoFarm` subtests.** With those rows in place, four of its five subtests go:
  `PeersNoRecordApprovesAreNamed` (`TestChoosePeer`'s row `ApprovedPeersOutsideTheListAreUnlisted` holds the peer choice, the new row its cause),
  `AnSSHDestinationMatchedByNoEntryNamesGateFarmPeers` and `AnSSHDestinationMatchedByTwoEntriesNamesGateFarmPeers`
  (`TestChoosePeer`'s rows `NoMatchWithTheListUnsetIsUnmatched` and `TwoMatchesWithTheListUnsetAreUnmatched` hold the choice, the widened row the count and key name),
  and `NoApprovalNamesTheApprovalsAndTheSetupScript`, which asserts only static text.
  `TheHubsSwitchOffKeepsEveryRunHere` stays as the one step of the farm switch turned off.
- **One peer-link test.** `TestPeerLinkFlows`, `tier1`, in `farmpeerlink_integration_linux_test.go`, carries `//lym:only finalize` and calls `t.Parallel`.
  It holds two parallel subtests, `PeerLinkDecidesWhichRunsReachAFarm` and `AnOwnUserRunnerTakesRunsOverThePeerLink`,
  each the body of the deleted test of that name building its own `newFarmRig`, since the peer-link steps rewrite the sender's record and the server's policy in place.
  `farmkit.SkipInsideFarmRun` and `requireSubordinateIDs` gate the own-user subtest alone.
  The merge adds one to the count and the four subtests above take four away.
  `requireSubordinateIDs` and the constants the own-user subtest reads move into `farmpeerlink_integration_linux_test.go` beside `TestPeerLinkFlows`,
  the emptied `farmlink_integration_linux_test.go` is removed with `git rm`, and the destination's file header names the own-user flow too.
- **Scripted fallbacks.** The shortage row of `fallbackCases` ("…fork: Resource temporarily unavailable…") goes:
  `TestFarmRerunCause`'s row "a failing run holding a shortage marker is rerun" holds its decision, and the kept crash rows reach the same `rerunAfterFarm` path.
  Every other scripted row stays, each end of the budget re-run, each tool-skip path and the kept-off re-run among them;
  the `noFarm` and listener rows that `TestFarmLeaseFlowsOnOneLiveFarm` runs are unchanged.
- **`TestFarmPair`.** Beside its root case it runs `gate farm pair --ssh ssh://alice@127.0.0.1:1` and asserts a nonzero exit,
  a refusal holding `logs in as \"alice\", and the farm's server runs as the farm user lymfarm` (the envelope escapes the quotes as for root),
  and no token file, which `PATTERN-gate-farm` names `gatecli`'s tests as holding.

`TestFarmListenerLifeCycle`, `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmWorktreeFlowsOnOneLiveFarm`, `TestFarmListenAuthenticatesTheFarm`, the Python and .NET farm fixture runs
and `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` stay with their markers and skips.

**ImpactSummary:** Test-only; two tier1 tests merge, four subtests and one scripted row go, TestFarmBar gains a row and TestFarmPair an assertion.
