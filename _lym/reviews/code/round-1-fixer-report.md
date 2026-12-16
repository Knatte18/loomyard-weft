---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Fixer-report, round 1

Every finding is fixed as proposed.
The commits, in order, are `c9bc585b2` (F7), `04dc765e6` (F11), `0341befc2` (F8, F17, F19), `16734f25d` (F1 to F6, F9, F10, F12 to F16, F18, F20) and `e4f6e149c` (the self-check's findings).
The group of the fourth commit is the files its findings share: `internal/gatecli` and `internal/farmserve/peers.go`, which F1 and F13 both change.

## What changed

- **F1** `internal/farmserve/connection.go`: `beginProvision` marks the connection `keptOffRefused` under `mu` when it answers down for `AdmitRowKeptOff` or `AdmitRowUnnamed`.
  `queueReport` now returns the admission it judged, and `reportQueue` calls `closeOnceKeptOffEnds` after each reread, on the change signal and on the timer.
  It closes the connection once neither verdict stands, so the sender connects again and its Provision is judged anew.
  Test: a subtest of `TestBeginProvisionRefusesWhatItCannotMeet` removes the keep-off from the policy file and waits for the farm to close the connection.
  Red-checked: with `closeOnceKeptOffEnds` returning false the subtest fails at its 10 s bound ("the connection stayed open after the keep-off was removed").
- **F2** `internal/gatecli/farmroute.go`: `placeRun` loops.
  A farm attempt that ran nothing, under a kept-off row, marks the granting peer failed and is placed again through `placeTier(run, failed)`, until a peer takes it or `failPlacement` halts it.
  `tierResult` and `runEnd` carry `localOnly`, set at the three returns of `runFarmAttempt` that say the run cannot be sent to any farm (`localReason`, `staysLocal`, the frame cap).
  Such a run still runs here.
  `runFarm` takes `after *farmRerun`.
  For a kept-off row a rerun cause goes to `rerunOnPeer`, which places the peer as a first attempt is placed and runs the one rerun there, and halts with `failPlacement`'s way forward when none can take it.
  `markRerun` holds the marks of a rerun's result, which `rerunAfterFarm` shares.
  `rerunOnFarm` returns the `farmUnconfirmedCause` cause for a kept-off row instead of taking local slots.
  `farmdoc.go` names the two cases that still run here: a run that cannot be sent, and the tests `runSkippedHere` moves.
  Test: `TestPlaceRun_AKeptOffRunWhoseLeaseRanNothingIsPlacedOnTheNextPeerAndNeverHere`.
  Red-checked: with the kept-off branch of `placeRun` disabled the test fails (the run stays on this machine).
- **F3** `internal/gatecli/farmchoice.go`: a failed request marks its peer failed unless `lostBriefly` says the peer is expected to dial, holds a newer connection, reports a `*farmRefusal`, or sits behind a draining or absent listener.
  A run with no local candidate also reads the farms for `refusalReportBound` (an injectable `execution.reportLag`) plus a period before the peer counts as failed.
  `forgiveReconnected` clears the mark of a peer whose farm reconnected since its failure, when every peer of such a run is marked.
  Tests: two rows of `TestPlaceTier_FarmRequestLostWithTheFarm` (the redial row now runs kept off, and a late refusal row) and `TestPlaceTier_AKeptOffRunTriesAPeerBackFromARedialAgain`.
  Red-checked: with the late-refusal reading disabled the refusal row fails; with an expected farm no longer counted as brief the redial test fails.
- **F4** `internal/gatecli/farmroute.go`, `farmchoice.go`: `listenerLeaser.Farm` wraps `errListenerPending` for a draining listener and for a listener that is not running with no bind failure.
  `decideRoute` counts it as an expected peer, which `DecideRoute` waits for only with no local candidate.
  `awaitPeers` and the ticker of `placeTier` call `startPendingListener`, which starts the listener again through the `execution.startListener` seam (`ensureFarmListener` by default).
  A start error replaces the cause of each such farm, so the run fails with the way forward the start names.
  Tests: two rows of `TestAwaitPeers`, `TestAwaitPeers_AListenerThatCannotStartEndsTheWaitWithItsCause` and `TestListenerLeaserFarm_ADrainingOrAbsentListenerIsPending`.
  Red-checked: with the restart disabled both draining tests fail at their 10 s bound; with the pending wrap removed the absent-listener row fails.
- **F5** `internal/farmcore/route.go`: `DecideRoute` counts an expected peer, and a brief refusal, only when this machine is no candidate.
  The `TestDecideRoute` row now wants `RouteHere`.
  `awaitPeers` lost `farmExpectBound`, its deadline and the local-candidate waiting line, and the comments follow.
  The redialing rows of `TestAwaitPeers` and `TestPlaceTier_FarmRequestLostWithTheFarm` run kept off.
  `farmdoc.go` and `_lym/landing/summary.md` follow.
  Red-checked: with the local-candidate exemption removed, the `TestDecideRoute` row and `TestAwaitPeers/ARunWithThisMachineAsCandidateDoesNotWaitForAFarmRedialing` fail.
- **F6** `internal/gatecli/farmthrottle.go`, `farmchoice.go`, `farmroute.go`: `farmThrottle(peer)` answers for one live peer.
  It returns none for an own-user peer and for a peer the call does not list, and otherwise reads the throttle of the hub's paired farm machine whose record names that destination.
  `hubThrottle` takes the destination, and `reachedAt` matches by user, host and port of the record's `ssh`, or by name for a record with none.
  `peerThrottle` is gone.
  `weighMachines`, `startWait` and the slot test ask per peer, `placement` carries `farmPeer`, and `placeRun` reads the granting peer's throttle and records none for a local grant.
  The name match uses the destination as written, which is unverified against the host `ssh -G` resolves: the code names it in the doc comment of `reachedAt`.
  `TestPlaceTier_AThrottleSetDuringAFarmWaitAsksAgainUnderIt` has a live peer whose destination matches its record.
  `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine` asserts a throttle on one machine reaches that destination alone.
  Red-checked: with `reachedAt` matching every record that test fails.
  The commit carries a `Loosened-Check` line: the combined assertion of a throttle beside an unreadable record's error is split, since a destination selects the one machine read.
- **F7** `internal/gateslot/chooser.go`: `ChooseMachine` gives a host with no run the first run time another candidate has.
  Test row `APeerWithNoRunTakesTheFirstRunTimeAnotherCandidateHas`.
  Red-checked: with the peers' fill removed the row fails (the second peer is picked).
- **F8** `internal/peercli`: `linkedHub` carries `SSH`, `Listen` and `FarmLanguage`.
  `keptOffStays` takes the record, builds `farmcore.PeerFacts` and names the one cause that holds (`noFarmCause`), with its way forward.
  `localBeamsOf` looks up the root's own `beam.gate_host`, named "the root", and a hub's beams error joins the others' instead of ending the list.
  `gateslot.FarmListenKeyName` is new.
  Test: the keep-off subtest of `TestPeerVerbs` now approves a peer and lists hubs for each cause, a hub reached through `gate.farm.ssh` alone and the root.
  Red-checked: with the listen-address cause disabled the subtest fails.
- **F9** `internal/gatecli/farmssh.go`, `pair.go`: `handFarmPairing` is the part of `startFarmOverSSH` that builds a peer's pairing, waits for the forward and sends the handoff.
  `lym gate farm pair` calls `handFurtherPeers` after the chosen peer's start, and a failure of one is a line naming that peer.
  The fact the review left unverified holds: `startForPeer` and `startEntryServer` in `internal/farmserve/entry.go` start a server for any hub whose pairing names the login's peer.
  The help of `pair`, `docs/gate-farm.md` and `doc.go` say so.
  No test: the hand-off needs a login over SSH.
- **F10** `docs/gate-farm.md`: placement over this machine and every connected live peer with ties by `gate.farm.peers` order, `keep-off` among the verbs that rewrite the script, and a passage on `lym peer keep-off`.
  `docs/overview.md` lists `keep-off`.
- **F11** `internal/dobbyengine/template.yaml` and `internal/beamsetting/beamsetting.go` word the `farm` host as the review asks.
  No other copy of the wording exists.
- **F12** `farm.go`, `farmdoc.go`, `run.go` (`tmuxTierRefusal`) and `doc.go` word the placement and the rerun as the review asks.
- **F13** `keptOffEntries` returns every entry, `execution.keptOff` is a list, and `failPlacement` names one removal per entry.
  `admit` in `internal/farmserve/peers.go` does the same.
  Tests: a row of `TestAdmitNamesTheShareOrTheCauseAndWayForward` and a row of `TestPlaceTier_AcrossPeers`.
  Red-checked: with one entry named, both rows fail.
- **F14** `weighMachines` weighs the peers with an empty local queue when this machine is barred and its pool cannot be read, and sets `LocalUnread`.
  `newSlotQueue` takes `max(slots, 1)`, so a pool of 0 slots needs no skip.
  No new test: the `FarmRequestLost` rows already run an unreadable pool.
- **F15** `runTest` words the listener's start failure by whether tier runs may still run here.
- **F16** the field comment, the comment of `Farm` and the wrong-peer message say the peer the run asks.
  `TestListenerLeaserFarm` follows.
- **F17** `refuseGrant`, `steerPeerGrantDeny`, the settings golden (rewritten through its own `-update` run, which changed only the steer) and the `Granting verbs` section of `doc.go`.
- **F18** `farmlisten.State.HubDownReason` returns empty while any peer's farm is up.
  `farmBarState` and `readFarmState` of `internal/hubview` use it.
  Test: `TestHubDownReason`.
  Red-checked: with the loop of further peers disabled the row of a further peer that is up fails.
- **F19** `runKeepOff` adds its note only when `policyNote` is not empty.
  The keep-off subtest expects no note while the policy file took the change, and a new subtest expects the note while the machine has no policy directory.
  Red-checked: with the note always added the first assertion fails, and with it never added the second fails.
- **F20** `awaitedDial` counts the start stamp only for the chosen peer, through `listenerLeaser.chosen`.
  Test: a row of `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial`.
  Red-checked: with the clause counting for every peer that row fails.

## Self-check

Three forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md`.
No fork returned no report, and none created a throwaway repository.

- fix-proposal, MEDIUM, F1 closes on any verdict but the two kept-off ones: disputed, premise false.
  `keptOffRefused` is a field of one connection (`connection.go`), so a close happens once per operator change of the policy, and the reconnected connection starts unmarked.
  No loop exists.
- fix-proposal, MEDIUM, F3 `waited` counts a wait for another peer: disputed, premise false.
  A peer that is up and not failed is a candidate, so `awaitPeers` returns at once without waiting (`farmchoice.go`, `awaitPeers`), and `waited` is true only when no candidate was up.
  A refusal past the grace gives `RouteFail`, so no loop follows from the other half either.
- fix-proposal, LOW, F5 `PeerStanding.Expected` doc stale: fixed.
- fix-proposal, LOW, F6 the name match reads the destination as written: fixed, the doc comment of `reachedAt` states it.
- fix-proposal, LOW, F2 `runSkippedHere` after a rerun: disputed, premise false.
  The review names the tests `runSkippedHere` moves as an exception, and the fork calls it intended.
- fix-code-correctness, MEDIUM, no bound on the login to a further peer: fixed, `handFarmPairing` bounds its context with `sshStartBound`.
- fix-code-correctness, LOW, a rerun that ran nothing places the tier anew: fixed, `rerunOnPeer` ends the tier with a line naming the peer and the cause.
- fix-code-correctness, LOW, no test of `handFurtherPeers`, the per-peer throttle at the grant, the unreadable-pool weighing and the F15 line: disputed, premise false.
  The rubric names a missing test of a single case that breaks nothing critical as no finding, and the fork rates it LOW and "not a defect".
- fix-code-consistency, LOW, the `farmdoc.go` paragraph on a call that asks for the farm: fixed.
- fix-code-consistency, LOW, `_lym/landing/summary.md` tests section: fixed, and `lym loom validate-description` passes.
  The fork left the sets of F6, F7, F9, F18 and F20 unchecked.

## Disputed

None of the review's findings is disputed.
The disputed self-check findings are named above.

## Deferred

None.

## Rulings

None reached this round.
