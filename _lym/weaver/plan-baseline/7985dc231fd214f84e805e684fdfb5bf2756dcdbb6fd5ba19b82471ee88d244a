# Card 3 — A farm offers one slot pool to all its senders

**Create:**
- `plan:lymnet/peerengine_test#TestSeveralSendersShareTheMachinesOnePool` -> `func TestSeveralSendersShareTheMachinesOnePool(t *testing.T)`

**Edit:**
- `lymnet/peerengine#Peer`
- `lymnet/peerengine#Record`
- `lymnet/peerengine#PolicyPeer`
- `lymnet/peerengine#Policy`
- `lymnet/peerengine#Policy.Pool`
- `lymnet/peerengine#policyOf`
- `lymnet/peerengine#Approval`
- `lymnet/peerengine#Approve`
- `lymnet/peerengine#SetSlots` -> `func SetSlots(dirs Dirs, slots int, farmUser bool) (Record, int, PolicyWrite, error)`
- `lymnet/peerengine#RAMRootSlots`
- `lymnet/peerengine/doc.go`
- `lymnet/farmserve#lease`
- `lymnet/farmserve#leaseSlots` -> `func leaseSlots(request farmwire.LeaseRequest, pool int) int`
- `lymnet/farmserve#scheduler.request` -> `func (s *scheduler) request(caller string, request farmwire.LeaseRequest, answer func(farmwire.LeaseAnswer))`
- `lymnet/farmserve#scheduler.resize` -> `func (s *scheduler) resize(pool int)`
- `lymnet/farmserve#scheduler.nextLocked`
- `lymnet/farmserve#scheduler.report`
- `lymnet/farmserve#connection.admit` -> `func (c *connection) admit() (farmcore.Admission, string)`
- `lymnet/farmserve#connection.queueReport`
- `lymnet/farmserve#connection.requestLease`
- `lymnet/farmserve#connection.queueLease`
- `lymnet/farmserve#connection.answerLease`
- `lymnet/farmserve#connection.beginProvision`
- `lymnet/farmserve#connection.reportQueue`
- `lymnet/farmserve#dialer.serve`
- `lymnet/farmserve#printPinnedPort`
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#answerLog.ask`
- `lymnet/farmserve#TestScheduler`
- `lymnet/farmserve#TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`
- `lymnet/farmserve#TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`
- `lymnet/farmserve#TestTheStatusRecordFollowsThePeersAndRunsAndRendersAsWatchLines`
- `lymnet/farmserve#newLeasedSession`
- `lymnet/farmserve#options`
- `lymnet/farmserve#kitPolicy`
- `lymnet/farmserve#TestFarmEntryServesItsCommandWordsAlone`
- `lymnet/farmserve#TestOwnUserServerConfinesAPeersRun`
- `lymnet/farmwire#Hello`
- `lymnet/farmwire#Handoff`
- `lymnet/farmwire#SlotsFlag`
- `lymnet/farmwire#QueueReport`
- `lymnet/farmwire_test#TestDecodePairing`
- `lymnet/farmwire/doc.go`
- `lymnet/testkit/farmkit#WriteSenderRecord`
- `lymnet/testkit/farmkit#writePolicyThroughRecord`
- `lymnet/testkit/farmkit#kitApproval`
- `lymnet/testkit/farmkit#setPeers`
- `lymnet/testkit/farmkit#PeerPolicy`
- `lymnet/peerengine_test#approveFarmPeer`
- `lymnet/peerengine_test#TestOfferRoundTripsIntoTheApprovingRecord`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/peerengine_test#TestRAMRootSizing`
- `internal/peercli#newCommand`
- `internal/peercli#runSlots` -> `func runSlots(out io.Writer, d deps, count string, yes bool) int`
- `internal/peercli#runApprove`
- `internal/peercli#slotsOnlyWayForward`
- `internal/peercli#askedSlots`
- `internal/peercli#approvalText`
- `internal/peercli#approvedResult`
- `internal/peercli#runRAMRoot`
- `internal/peercli#runList`
- `internal/peercli/doc.go`
- `internal/peercli#TestPeerVerbs`
- `internal/gatecli#reapprovalSteps`
- `internal/gatecli#farmInstallCommand`
- `internal/gatecli#farmStartCmd`
- `internal/gatecli#farmThrottleCmd`
- `internal/gatecli#farmThrottleSetCmd`
- `internal/gatecli/doc.go`
- `internal/gatecli/farmdoc.go`
- `internal/gatecli#writeSenderRecord`
- `internal/gatecli#farmPeer`
- `internal/gatecli#peerPolicy`
- `internal/gatecli#peerLink.stayWhenPeerIsAtItsCap`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli#TestPeerLinkFlows`
- `internal/gatecli#TestFarmLackingWarning`
- `internal/machinecli#serveOwnUser`
- `internal/farmlive_test#farmUserOptions`
- `internal/farmlive_test#approve`
- `internal/gateslot#Config`
- `internal/gateslot#retiredFarmSlots`
- `internal/gateslot#retiredFarmSlotsKey`
- `internal/gateslot/doc.go`
- `internal/viewcli#readPeers`
- `internal/viewcli/doc.go`
- `internal/hubview#FarmPeerRow`
- `internal/hubview#FarmFacts`
- `internal/hubview/doc.go`
- `internal/hubview/templates/farm.html`
- `internal/hubview#TestFarmPanel`
- `docs/gate-farm.md`
- `docs/overview.md`
- `docs/hub-view.md`

**Delete:**
- `lymnet/peerengine_test#TestPoolSumsTheApprovedCapsWithACapBelowOneCountingAsOne`
- `lymnet/farmserve#peerShare`
- `lymnet/farmserve#scheduler.withinCapLocked`
- `lymnet/farmserve#scheduler.peerSlots`
- `lymnet/farmserve#scheduler.peerSlotsLocked`
- `lymnet/farmserve#answerLog.askAs`
- `lymnet/farmserve#TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits`

**Intent:** D9: a farm offers one pool of run slots, and caps per peer go away.

`Record` and `Policy` gain `Slots`, JSON name `slots`, the machine's pool; `Peer.Slots` and `PolicyPeer.Slots` go.
`Policy.Pool` is 0 while the policy holds no peer, else `Slots` with a value below 1 counting as 1.
`Approval.Slots` now sets the machine's pool when positive and leaves the recorded one otherwise.
`lym peer approve --slots` sets it; without the flag the verb asks as today only while the record holds no pool.
`SetSlots` changes the pool, refuses nothing itself and returns the count it replaced.
`lym peer slots <count>` takes the count alone, with today's yes, `--yes`, strand refusal and refusal of a count below 1.
Its refusal of an unapproved machine goes with the argument.
`RAMRootSlots` returns the recorded pool, or `DefaultSlots` with none recorded.

The scheduler grants by the sender's priority, then arrival, inside the pool alone, so `request`, `resize`, `leaseSlots` and `admit` lose the share.
`connection.answerLease` drops the branch that queues a lease again when its peer is over its cap.
The queue report names the pool's free slots; `scheduler.report` keeps its peer argument, which marks the peer's own runs.
Every caller of a re-signed member is listed above, and every literal that sets `Peer.Slots` or `PolicyPeer.Slots`.

Reworded texts, found with `grep -rnE 'sum of the (caps|slots)|approved (caps|slots)|slot cap|--slots' --include=*.go --include=*.md lymnet internal docs`:
they say the pool where they said a sum of caps, and no re-approve command names `--slots`.
The farm panel shows the pool once, as `FarmFacts.Slots`, and `FarmPeerRow` loses `Slots`.

Tests, all in existing tables:

- `TestSeveralSendersShareTheMachinesOnePool` takes the place and the body of
  `TestPoolSumsTheApprovedCapsWithACapBelowOneCountingAsOne`, the renamed pool test.
- The renamed pool test has two senders under one pool of 3, a pool below 1 that counts as 1, and no peer that gives 0.
- `TestRAMRootSizing` sizes the root from the recorded pool, with two peers recorded.
- `TestScheduler` drops the subtests `ARaisedCapGrantsThePeersRequestThatWaitedUnderTheOldCap` and
  `APeerAtItsCapWaitsWhileAnotherPeersRequestIsGrantedAndIsGrantedOnItsRelease`, since no cap is left.
  `APeersReportNeverCountsLessThanNoFreeSlot` and `APeersReportHoldsItsOwnRunsAndTheSlotsOtherPeersLeaveFree` stay, over the pool.
  `ASecondRequestWaitsForTheRelease` takes its two requests from two senders, so it holds that they share the pool.
- The deleted lowered-cap test covered a cap alone; `ALoweredPoolLeavesGrantedRunsTheirSlotsAndGrantsNothingNewUntilTheyEnd` covers a lowered pool.
- `peerLink.stayWhenPeerIsAtItsCap` fills the pool in place of the cap.
- The slots rows of `TestPeerVerbs` change the pool, refuse a count below 1, and refuse a strand with and without `--yes`.

`Hello` and `Handoff` change comments alone, so the member lists of `TestDecodePairing` stay as they are.

The `tier0` tests here gain and lose rows and together add under 0.2 seconds.
What it lets through: one busy sender can fill the pool until its runs end, which D9 accepts; the pool still bounds the machine.

**ImpactSummary:** The record, the policy file and `lym peer slots` change shape; the scheduler, the farm panel and the RAM root read one count.

**Commit:** 3: offer one slot pool per farm in place of a cap per peer
