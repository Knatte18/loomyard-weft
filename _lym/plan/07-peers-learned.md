# Card 7 — Joined machines learn each other, and offers and approvals go

**Create:**
- `plan:lymnet/peerservice_test#TestJoinedMachinesLinkAndNoOtherDoes` -> `func TestJoinedMachinesLinkAndNoOtherDoes(t *testing.T)`
- `plan:lymnet/farmcore#PeerNoneLinked` -> `const PeerNoneLinked PeerBar = 1`
- `plan:lymnet/peerengine_test#TestLearningAPeerFollowsItsProvenKey` -> `func TestLearningAPeerFollowsItsProvenKey(t *testing.T)`
- `plan:internal/peercli#TestPeerLinkServesOnlyALinkedSendersHub` -> `func TestPeerLinkServesOnlyALinkedSendersHub(t *testing.T)`
- `plan:lymnet/peerservice_test#pair.addThird` -> `func (p *pair) addThird(t *testing.T) peerengine.Dirs`
- `lymnet/peerengine/learn.go`
- `plan:lymnet/peerengine#Sighting` -> `type Sighting struct`
- `plan:lymnet/peerengine#Learned` -> `type Learned struct`
- `plan:lymnet/peerengine#LearnVerdict` -> `type LearnVerdict int`
- `plan:lymnet/peerengine#LearnPeer` -> `func LearnPeer(dirs Dirs, sighting Sighting, farmUser bool) (Learned, error)`
- `plan:lymnet/peerengine#RecordPeerWord` -> `func RecordPeerWord(dirs Dirs, peer string, word Offer, farmUser bool) (PolicyWrite, error)`
- `plan:lymnet/peerengine#RecordBlockedBy` -> `func RecordBlockedBy(dirs Dirs, peer string) error`
- `plan:lymnet/peerengine#renamePeerKey` -> `func renamePeerKey(dirs Dirs, from, to string) error`
- `plan:lymnet/farmcore#PeerNotFarming` -> `const PeerNotFarming PeerBar = 7`
- `plan:lymnet/farmcore#PeerBlocksUs` -> `const PeerBlocksUs PeerBar = 8`
- `plan:lymnet/testkit/farmkit#LinkPeer` -> `func LinkPeer(t testing.TB, dirs peerengine.Dirs, farmUser bool, word peerengine.Offer)`

**Edit:**
- `lymnet/peerengine#Peer`
- `lymnet/peerengine#Offer`
- `lymnet/peerengine#OfferRequest`
- `lymnet/peerengine#BuildOffer`
- `lymnet/peerengine#Pending`
- `lymnet/peerengine#DiscoveryKey`
- `lymnet/peerengine#dropMarkedPastCap`
- `lymnet/peerengine#SyncLinkLine`
- `lymnet/peerengine#approvedPackages`
- `lymnet/peerengine#policyOf`
- `lymnet/peerengine#SetSlots`
- `lymnet/peerengine/doc.go`
- `lymnet/peerengine_test#TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`
- `lymnet/peerengine_test#offeredKey`
- `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`
- `plan:lymnet/peerengine#Join`
- `lymnet/farmwire#PeerLink`
- `lymnet/farmwire#PeerOffer`
- `lymnet/farmwire/doc.go`
- `lymnet/farmwire_test#TestDecodePairing`
- `lymnet/peerservice#Discovery`
- `lymnet/peerservice#Discovery.exchange`
- `lymnet/peerservice#Discovery.ownOffer`
- `lymnet/peerservice#readPeerOffer`
- `lymnet/peerservice#Discovery.link`
- `lymnet/peerservice#Discovery.takeFrame`
- `lymnet/peerservice#Discovery.writeLink`
- `lymnet/peerservice#Discovery.stillApproves`
- `lymnet/peerservice#Discovery.sendRound`
- `lymnet/peerservice#Discovery.ownLinkFrame` -> `func (d *Discovery) ownLinkFrame() (farmwire.PeerLink, error)`
- `lymnet/peerservice#Discovery.dropLink`
- `lymnet/peerservice#Meeting`
- `lymnet/peerservice#RecordMeeting`
- `lymnet/peerservice#loop.refresh`
- `lymnet/peerservice#loop.kicked`
- `lymnet/peerservice/doc.go`
- `lymnet/peerservice_test#machine`
- `lymnet/peerservice_test#startPair`
- `lymnet/peerservice_test#meetingState`
- `lymnet/peerservice_test#pair`
- `lymnet/peerservice_test#meetingsOf`
- `lymnet/peerservice_test#wantMeetings`
- `lymnet/peerservice_test#TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser`
- `lymnet/farmcore#PeerEntry`
- `lymnet/farmcore#PeerChoice`
- `lymnet/farmcore#ChoosePeer`
- `lymnet/farmcore/doc.go`
- `lymnet/farmcore_test#TestChoosePeer`
- `lymnet/farmcore#BarNoPeer`
- `lymnet/farmserve#readPolicy`
- `lymnet/farmserve#pruneRevokedPeers`
- `lymnet/farmserve#Options`
- `lymnet/farmserve#Run`
- `lymnet/farmserve#serveStored`
- `lymnet/farmserve#dialer.barsLoopback`
- `lymnet/farmserve#dialer.pinnedPort`
- `lymnet/farmserve#ownUserRAMRootSize`
- `lymnet/farmserve#connection.requestLease`
- `lymnet/farmserve#RunMode`
- `lymnet/testkit/farmkit#Pairing`
- `lymnet/testkit/farmkit#PeerPolicy`
- `lymnet/farmserve#refusalToLogIn`
- `lymnet/farmserve#server.openHub`
- `lymnet/farmserve#linkFailure`
- `lymnet/farmserve#pairingWayForward`
- `lymnet/farmserve#loadPairings`
- `lymnet/farmserve#machine.provision`
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve_test#approveWithoutPolicy`
- `lymnet/farmserve_test#loginOffer`
- `lymnet/farmserve_test#TestAPeersLoginIsHeldToItsForcedCommandAndPorts`
- `lymnet/farmserve_test#TestARevokedKeysHeldForwardKeepsItsPortsParked`
- `lymnet/testkit/farmkit#WriteSenderRecord`
- `lymnet/testkit/farmkit#writePolicyThroughRecord`
- `lymnet/testkit/farmkit#setPeers`
- `lymnet/netdirs#PeerPendingName`
- `internal/peercli#newCommand`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#runList`
- `internal/peercli#noFarmCause`
- `internal/peercli#unlinkedHubPeers`
- `internal/peercli#unlinkedWayForward`
- `internal/peercli/doc.go`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli#TestPeerJoin`
- `internal/peercli#TestPeerStart`
- `internal/peercli#confirmPrompt`
- `internal/peercli#TestUnlinkedHubPeersCountsAnOwnUserPeerOnlyWhenTheListNamesIt`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#choosePeerFarm`
- `internal/gatecli#peerCause`
- `internal/gatecli#otherPeerLine`
- `internal/gatecli#farmInstallCommand`
- `internal/gatecli#errFarmKeyRefused`
- `internal/gatecli#errFarmUnasked`
- `internal/gatecli#sshRefusal`
- `internal/gatecli#askFarmPort`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#pairDialingPeer`
- `internal/gatecli/doc.go`
- `internal/gatecli#TestChoosePeerFarm`
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#TestFarmLackingWarning`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli#peerLink.approve`
- `internal/gatecli#peerLink.stayAfterEitherSideRevokes`
- `internal/gatecli#peerLink.dropAnEarlierBuildsPairing`
- `internal/creelcli#peerLinkStep`
- `internal/creelcli#meetingOf`
- `internal/creelcli/doc.go`
- `internal/creelcli#TestSlackBridge`
- `internal/creelcli#TestCreelCLI`
- `internal/slackengine_test#TestBridgeSend`
- `internal/creelengine#peerLinkWayForward`
- `internal/creelengine/doc.go`
- `internal/farmlive_test#approve`
- `internal/shellguard#steerPeerGrantDeny`
- `internal/shellguard#peerGrantCommandPattern`
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard/doc.go`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `internal/stopclass#actionTable`
- `internal/stopclass/doc.go`
- `internal/relayengine_test#TestRelay_AnswersAQuestionAtEveryLevel`
- `internal/relayengine_test#TestRelay_HoldsAHaltOnlyTheOperatorSettles`
- `internal/heddleengine/glossary.md`
- `internal/heddleengine/glossary-core.md`
- `internal/lymdirs#FarmPolicyFileName`
- `internal/lymdirs/doc.go`
- `lymnet/netdirs#FarmPolicyFileName`
- `internal/boardengine#userTypeDescription`
- `internal/boardengine/doc.go`
- `contracts/specs/board-policy-notes-spec.md`
- `contracts/stencils/autonomy/autonomy-answerer.md`
- `internal/gatecli/farmdoc.go`
- `cmd/lym#hubFactsReader`
- `cmd/lym#TestFarmRunRoute`
- `cmd/lym#allowedNetworkEncoders`
- `cmd/lym#excludedModules`
- `docs/gate-farm.md`
- `docs/overview.md`
- `docs/languages.md`
- `docs/rust-hub.md`
- `pattern/PATTERN-peer-join.md`
- `pattern/PATTERN-gate-farm.md`
- `pattern/PATTERN-agent-addressing.md`
- `pattern/PATTERN-lym-files.md`
- `pattern/PATTERN-network-module.md`

**Delete:**
- `lymnet/peerservice_test#TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`
- `lymnet/farmcore#PeerNoneApproved`
- `lymnet/peerengine_test#TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`
- `internal/peercli#TestPeerLinkRefusesAllButAnApprovedPeersHub`
- `lymnet/peerengine/pairing.go`
- `lymnet/peerengine/pairing_test.go`
- `lymnet/peerengine#Approval`
- `lymnet/peerengine#Approve`
- `lymnet/peerengine#takePending`
- `lymnet/peerengine#pinWhenTrustingNone`
- `lymnet/peerengine#withDeclinedHubs`
- `lymnet/peerengine#checkOffer`
- `lymnet/peerengine#DeclinedHub`
- `lymnet/peerengine#droppedHubs`
- `lymnet/peerengine#MakeOffer`
- `lymnet/peerengine#PendingOffer`
- `lymnet/peerengine#PendingOffer.Digest`
- `lymnet/peerengine#PendingSource`
- `lymnet/peerengine#RecordPending`
- `lymnet/peerengine#PendingOffers`
- `lymnet/peerengine#removePending`
- `lymnet/peerengine#unexpiredOffers`
- `lymnet/peerengine#ErrTwoPendingOffers`
- `lymnet/peerengine#ErrPendingFull`
- `lymnet/peerengine#ensureUnmarkedKey`
- `lymnet/peerengine_test#offerToken`
- `lymnet/peerengine_test#approveFarmPeer`
- `lymnet/peerengine_test#recordPending`
- `lymnet/peerengine_test#wantPin`
- `lymnet/peerengine_test#TestOfferRoundTripsIntoTheApprovingRecord`
- `lymnet/peerservice#Discovery.recordWhenNeeded`
- `lymnet/peerservice#needsApproval`
- `lymnet/peerservice#hubAnswered`
- `lymnet/peerservice#containsAll`
- `lymnet/peerservice#approvesPeer`
- `lymnet/peerservice_test#pendingOf`
- `lymnet/peerservice_test#approvePending`
- `lymnet/peerservice_test#wantPendingHubs`
- `lymnet/peerservice_test#wantNoPending`
- `lymnet/testkit/farmkit#kitApproval`
- `internal/gatecli#reapprovalSteps`
- `internal/peercli#runOffer`
- `internal/peercli#offeredHubs`
- `internal/peercli#offerLogin`
- `internal/peercli#offerDestination`
- `internal/peercli#farmDestination`
- `internal/peercli#portWithoutScheme`
- `internal/peercli#recordedPort`
- `internal/peercli#quoted`
- `internal/peercli#tailnetAddress`
- `internal/peercli#tailnetLookupBound`
- `internal/peercli#hubsFlag`
- `internal/peercli#offerFlag`
- `internal/peercli#noReleaseTravelsNote`
- `internal/peercli#hubsWayForward`
- `internal/peercli#hubChoicePrompt`
- `internal/peercli#slotsPrompt`
- `internal/peercli#approveRequest`
- `internal/peercli#approvalSubject`
- `internal/peercli#runApprove`
- `internal/peercli#slotsOnlyWayForward`
- `internal/peercli#subjectOf`
- `internal/peercli#admittedHubs`
- `internal/peercli#hubChoices`
- `internal/peercli#declinedHubs`
- `internal/peercli#hubChoiceText`
- `internal/peercli#chosenHubs`
- `internal/peercli#askedSlots`
- `internal/peercli#heldHubs`
- `internal/peercli#undeclinedHubs`
- `internal/peercli#approvalText`
- `internal/peercli#hubPackages`
- `internal/peercli#approvalFailure`
- `internal/peercli#approvedResult`
- `internal/peercli#harness.recordPendingFrom`
- `internal/peercli#harness.offerToken`
- `internal/peercli#pairing`
- `internal/peercli#pairingOf`
- `internal/peercli#pairingCodeShape`
- `internal/peercli#approvedPool`
- `internal/peercli#approvedPoolOf`

**After:**
- `2-encrypted-peer-link`
- `4-join-with-a-role`
- `5-role-decides-runs`
- `6-leave-block-and-forget`

**Intent:** D3 and the core of D14: two joined machines on one tailnet user link with no approval, and each records the other's half of the role.
`lym peer offer`, `lym peer approve`, the pairing code and pending offers go.

**Learning.** `Peer` gains `Node`, `Proven`, `Sends`, `Farms`, `BlockedBy` and `Unbound`, and loses `Declined`.
A `Sighting` holds a name, a public key a connection proved, a node id, and whether this machine's own tailnet status lists the far address.
An empty node id, in a block, an entry or a sighting, matches nothing.
`LearnPeer` first unmarks this machine's own key that the connection proved, whatever its verdict, since the other side may have recorded it.
`LearnPeer` decides in one update of the record, in this order:

1. A proven key or a node id that a block holds, or a blocked name, is refused; the verdict says whether the key itself is blocked.
2. A proven key an entry holds is that peer.
   It becomes `Proven`, and a missing node id is filled when the status vouches.
   A new name moves the entry to that name, unless another entry holds it; the entry then keeps its old name.
   The move carries the flags of the join, the key file through `renamePeerKey`, and the key line under the new name.
3. A name an entry holds under another key is refused when that entry is `Proven`.
   An entry not yet proven takes the new key from the same node id alone; its join flags drop, and the entry keeps in `Unbound` which ones.
   `lym peer list` says so with the join that names the machine again, and the next `Join` that names the list clears it.
   A later join that names a machine it found is what records an entry not yet proven.
4. A sighting the status does not vouch for is refused as unlearned.
5. At 64 entries it is refused as full, with `lym peer block <machine>`, or `lym peer leave` on a machine no longer used, as the way forward.
6. Otherwise it adds the peer, so a second name with a second key from one node id is a second peer.

**The exchange.** The answering side picks its key by the claimed key's entry or block when it holds one, and by the name it was told otherwise.
So a blocked machine under a new name still meets the key it recorded, and takes the word of the block.
The dialling side looks up the key of message 2, then the name, then makes a key for the name.
So a renamed machine meets the key its peer recorded, whichever of the two dialled.
After the proofs each side calls `LearnPeer` with the proved key and sends its `PeerVerdict`.
A proven blocked key is told of the block alone, and no other refusal gives more than one fixed word: unlearned, name held by another key, or full.
A side that is told it is blocked records `BlockedBy` through `RecordBlockedBy`; the next link clears it.
The offers and link frames follow only when both verdicts admit.
A dialling side keeps what it learned when the other side answers unlearned, since the other one learns by dialling back.

**The word.** `Offer` stays as what a machine says of itself on the link and gains `Send` and `Farms`, the second for this receiver alone.
`Discovery.ownOffer` fills both from the record. `PeerLink.Approves` goes, with its JSON name `approves` in `TestDecodePairing`'s list.
`RecordPeerWord` writes the peer's mode, SSH destination, hubs with packages, and role halves, only when one of them changed.
It pins a port for each hub named, frees none that a hub keeps, and parks the ports of a hub no longer named on a farm-user machine.
It refuses a package name that is no Debian package name, and with no port left it logs and keeps the earlier hubs.
A word with a user and no host records no destination.
The link re-reads the record at each wake and ends once the entry is gone, its key changed, or the machine left.
A blocked machine with an open link gets one `PeerVerdict` that names the block before the link closes.
`SyncLinkLine` keeps a line for an own-user peer that farms for this machine while this machine joined with `--send`, and for no other.
The peer service calls it after `RecordPeerWord`; `Dirs.Lym` and `Dirs.AuthorizedKeys` reach it through `Host.Peers`, and `runPeerServiceMode` sets them.

**Placement.** `PeerEntry` gains `Farms` and `BlockedBy`.
`ChoosePeer` skips a listed peer whose word says it does not farm for this machine, and answers `PeerNotFarming` when that leaves none.
`PeerBlocksUs` is the answer when every linked candidate blocks this machine.
`peerCause` names the farm machine and `lym peer join --farm-for` there for the first,
with this machine added to the ones the farm covers already, since the flag replaces its list;
and `lym peer block <this machine> --remove` there for the second.
`PeerNoneLinked` names `lym peer join` on the other machine.
`PeerUnreachable`, a peer whose word named no farm-user destination, names `lym peer start` there and the root steps it prints,
or `lym peer join --own-user` there and that machine in `gate.farm.peers` here.
The idle warning of `loop.refresh` names its cause and joining the machine to the tailnet untagged.
`PeerChoice.Unapproved` becomes `Unlinked`.

**Meetings.** `Meeting` loses `Approves` and gains `Cause`, why no link stands.
A cause with no entry behind it is kept for the 64 newest machines.
`lym peer list` prints a name held under another key with `lym peer forget <machine>`, and the machines turned away at 64.

**Key store.** `peerengine.Pending` keeps the marked keys alone; an `offers` member an earlier build wrote is never read.
A proof unmarks this machine's key for that name, so `dropMarkedPastCap` takes only keys no connection has proved, as D4 asks.

**Names replaced.** Each new test takes the place and the body of an old one, which the card then changes as said here:
`TestJoinedMachinesLinkAndNoOtherDoes` of `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`,
`TestLearningAPeerFollowsItsProvenKey` of `TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`,
and `TestPeerLinkServesOnlyALinkedSendersHub` of `TestPeerLinkRefusesAllButAnApprovedPeersHub`.
`PeerNoneLinked` takes the place of `PeerNoneApproved`, and every use of the old name takes the new one.

**Deleted tests.** `pairing_test.go` holds one test, `TestBothMachinesDeriveTheSamePairingCode`, dropped with the code.
`TestOfferRoundTripsIntoTheApprovingRecord` goes with the token approval;
its package-name refusal moves to a row of `TestLearningAPeerFollowsItsProvenKey` through `RecordPeerWord`.
Of the renamed pending test, the key cap stays with the same literals and the pending caps go.
`TestPeerVerbs` loses every row of the offer and approve verbs; its list, keep-off, slots, leave, block and forget rows stay, over `farmkit.LinkPeer`.

**Tests.**

- `TestLearningAPeerFollowsItsProvenKey`, `tier0`, under 0.3 seconds: one table over `LearnPeer`,
  with a row per numbered rule above, the literal name, node and flags after each, and the 65th machine.
  The rows of an entry not yet proven seed that entry in the record.
  A block with no node id leaves a known peer with none admitted, and a key proved to an unlearned caller survives the key cap.
  It replaces the area the approve test held.
- `TestJoinedMachinesLinkAndNoOtherDoes`, tier1, keeps card 2's relay and replay subtests, the letter subtest
  and `EndsAnExchangeWhoseOfferNamesAnotherMachineThanTheHello`.
  Its other subtests become rows of: two joined machines link with no step and each lists the other's halves;
  a third machine joins through `pair.addThird`, and after one recheck both linked machines list it;
  a machine of another user, a tagged one and one with no join do not link; `startPair` waits for no timer of a side that has not joined;
  a known name with a new key is refused, from the same node and from another, and the entry stays;
  a renamed machine that proves its key keeps its entry, dialling and dialled;
  a machine blocked while linked has its link ended and holds `BlockedBy`,
  and when it comes back under a new name on the same node it stays out and holds `BlockedBy` still.
- `TestChoosePeer`, `TestFarmBar` and `TestChoosePeerFarm`, `tier0`: a peer that does not farm for this machine, and one that blocks it,
  each naming the machine to change.
- The other listed `tier0` tests change fixtures or wording and add no time; together this card adds under 0.6 seconds.

**Texts.** The search is ``grep -rniE 'approv|pairing code|peer offer|pending offer|token flow' lymnet internal/{peercli,gatecli,machinecli,creelcli,creelengine,viewcli,hubview,shellguard,stopclass,relayengine,heddleengine,lymdirs} cmd/lym docs pattern contracts``,
without the Slack relay's own `lym approve`, plan approval and autorun.
Every remaining hit on a peer says linked, joined or covered, file header comments and `confirmPrompt` included.
The `deps` seams `tailnet`, `hostName`, `sshdAnswers` and `ask` go with their last reader. `stopclass`'s example becomes `lym peer join`, and with it the autonomy row in `docs/overview.md`.
The glossary files take the lines `peer`, `opt-in` and `peer service` word for word from D16 and lose `pairing code`;
the core file takes each line it holds today.
The guard row drops `approve`.
`pattern/PATTERN-peer-join.md` replaces its Discovery and yes sections with what this card holds and the renamed test,
`pattern/PATTERN-gate-farm.md` changes no rule but the test and wording it names, and the other pattern files name the renamed test and the key store.

What it lets through: any opted-in, untagged machine of the operator's tailnet user becomes a peer with no yes on this machine.
The bound is the role: a run needs `--farm-for` on the farm and `--send` on the sender, and `RecordPeerWord` can grant neither.
A key line it writes runs `lym peer link` alone.
A caller that completes a proof leaves one key file per name it gives, past the cap; that is D4's rule, and only the ports' own admission bounds it.

**ImpactSummary:** The pairing flow is replaced end to end; every fixture that approved a peer now links one, and every message that named an approval changes.

**Commit:** 7: learn peers over the tailnet and drop offers and approvals
