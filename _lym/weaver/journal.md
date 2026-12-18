## Batch 01-tailnet-status, attempt 1

Card 1 added lymnet/tailnet (status.go holds Read, Parse, Discovers, Dials, Admits; Node and Status are exported).
The module path is github.com/Knatte18/lymnet; Parse sorts peers by address and Dials sorts its result.
The card gate ran once after the card's work, before the commit; it passed and the commit has no later change.

Reads:
- `cmd/lym/networkmodule_test.go` lines 93-98: the networkLayerPackages and farmLayerPackages lists a new lymnet package is placed in
- `lymnet/spawn/spawn.go` lines 33-60: Command and OutputQuiet, the way a lymnet package runs a program

## Batch 02-offer-public-data, attempt 1

Card 2 added to peerengine: Offer.Hubs/SSHUser/SSHPort, OfferHub, BuildOffer, EncodeOffer, Offer.WithHost, OfferLogin, SSHDAnswers, checkPackages.
An offer of a machine that trusts no key has an empty ReleaseKey. Approve still calls requireTrust, and checkOffer compares keys only when the offer names one.
linkedHub now carries Origin and Packages (peercli/link.go#offerPackages); deps.sshdAnswers is stubbed true in newHarness.
A card that rewords a way forward may break a test outside its targets: internal/gatecli TestFarmBar pins peerCause's text.

Reads:
- `lymnet/peerengine/offer.go`: Offer, OfferHub, BuildOffer, OfferLogin, ReadOffer, requireTrust, ensurePeerKey
- `lymnet/peerengine/record.go` lines 100-265: Approval, Approve, checkOffer, cleanOrigins
- `internal/peercli/verbs.go`: runOffer, offeredHubs, offerLogin, offerDestination, runApprove
- `internal/peercli/cli.go` lines 50-145: deps and productionDeps
- `internal/peercli/cli_test.go` lines 40-110: the harness type and newHarness

## Batch 03-pairing-code, attempt 1

Card 3 added peerengine.PairingCode(a, b Offer) (pairing.go).
Card 4 added the pending store (pending.go): PendingOffer, MarkedKey, Pending, PendingSource, ErrPendingFull, RecordPending, PendingOffers, DiscoveryKey, unmarkKey.
Lists keep first-arrival order, and "oldest" means earliest in that order; a re-exchanged offer keeps its place.
MakeOffer now removes the peer's mark; Approve does not yet (card 5 does).

Reads:
- `lymnet/peerengine/pending.go`: the pending store's types, RecordPending, PendingOffers, DiscoveryKey, unmarkKey
- `lymnet/peerengine/pairing.go`: PairingCode and its constants
- `lymnet/peerengine/record.go` lines 103-241: Approval, Approve, checkOffer
- `lymnet/peerengine/offer.go` lines 100-200: BuildOffer, MakeOffer, OfferLogin
- `lymnet/peerengine/peerengine_test.go` lines 37-119: machineDirs, offerToken, approveFarmPeer, offeredKey helpers

## Batch 05-approve-from-pending, attempt 1

Card 5 added Approval.Pending/PendingDigest, takePending, pinWhenTrustingNone, DeclinedHub, AcceptedHub.Packages and Peer.Declined.
ErrTwoPendingOffers is in pending.go, beside an unlisted unexported removePending; withDeclinedHubs and approvedPackages are in record.go.
Approve returns the changed record with the error when the pin, unmark or pending removal fails after the record update.
A hubs-and-slots change that takes a declined hub back records no packages for it until an offer names it; the card gives such a hub none.
LackingRootSteps now returns approvedPackages' refusal on a farm-user machine.
lymnet is its own module: compile-check it with `env -C lymnet go vet ./peerengine`.

Reads:
- `lymnet/peerengine/record.go`: Record, Peer, AcceptedHub, DeclinedHub, Approval, Approve, takePending, pinWhenTrustingNone, approvedPackages, checkOffer
- `lymnet/peerengine/pending.go`: pending store: PendingOffer and Digest, RecordPending, PendingOffers, removePending, DiscoveryKey, unmarkKey
- `lymnet/peerengine/peerengine_test.go` lines 37-160: test helpers machineDirs, offerToken, approveFarmPeer, recordPending, wantPin
- `internal/peercli/verbs.go` lines 295-320: the peerengine.Approve call of the approve verb

## Batch 06-package-lines-name-peer-start, attempt 1

The lacking-package way forward is now one long clause naming `lym peer start`; it is written out in
internal/gatecli farmInstallCommand (which lost its packages parameter) and again in lymnet farmserve's provision.

Reads:
- `internal/gatecli/farmlacking.go`: the lacking-package notice, farmLackingWarning and farmInstallCommand
- `lymnet/farmserve/provision.go` lines 289-328: machine.provision and its lacking-package way forward

## Batch 07-hub-facts-reader, attempt 1

Card 7 added lymnet/peerservice (doc.go, hubfacts.go: Hub, HubFacts), netkit.HubFactSets and StandInHubFacts, and cmd/lym hubFactsReader (hubfacts.go).
The dotnet row's SystemPackages are libunwind8 and libicu-dev, so the `one` set carries four packages (git, libssl-dev, libunwind8, libicu-dev), not the card's three.
The `two` set's second hub names the package jq: a hub with no gate.farm.packages set gets the template default, so a set cannot hold a hub with no package.
The reader repeats peercli's offerPackages logic as farmPackages in cmd/lym; card 9 or later may fold the two.
The tier1 cmd/lym cost baseline was raised with lym gate baseline raise, since the contract test builds four real hubs.

Reads:
- `internal/peercli/link.go` lines 25-107: linkedHub, offerPackages and liveHubs, the model for the hub facts reader
- `cmd/lym/networkmodule_test.go` lines 93-98: the networkLayerPackages list a new lymnet package is placed in

## Batch 08-offer-exchange, attempt 1

Card 8 added peerservice.Discovery (discovery.go: Run, loop, seams) and the exchange (exchange.go: exchange, ownOffer, needsApproval, frames), farmwire FramePeerHello/FramePeerOffer and PeerHello/PeerOffer.
The exchange handshakes farmwire under a public discovery token (exchange.go discoveryToken); admission is by tailnet status alone, and a test peer proves with peerservice.DiscoveryToken from export_test.go.
ownOffer passes FarmUser false to BuildOffer so the exchange never writes the peer record; it forms the offer's SSH from the first IPv4 of Self, or SSHUser and SSHPort with no host.
The meeting test uses its own mutableFacts, since no netkit set adds a package to a hub; the tier0 test uses StandInHubFacts set "one".
The gate's cold fixer rewrapped comments to the line rules in five files after the first gate run; the commit holds the fixed text.
lymnet is its own module: compile-check it with `env -C lymnet go vet ./peerservice`.

Reads:
- `lymnet/peerengine/pending.go`: RecordPending, PendingOffers, DiscoveryKey, ErrPendingFull and the pending store's caps
- `lymnet/peerengine/offer.go` lines 49-212: Offer, OfferHub, OfferRequest, BuildOffer, EncodeOffer, WithHost, OfferLogin, SSHDAnswers
- `lymnet/peerengine/record.go` lines 18-135: Mode, AcceptedHub, DeclinedHub, Peer, Record, ReadRecord and Approval
- `lymnet/farmwire/conn.go` lines 62-100: Handshake, the token-keyed proof both ends of an exchange run
- `cmd/lym/daemonwakeups_test.go` lines 25-92: unboundedWaitFiles, the list a loop's file joins

## Batch 09-peer-service-discovers, attempt 1

Card 9 added peerservice InWSL and DistroAddress (wsl.go), Discovery.Kick (kick channel made lazily; Run keeps one timer across kicks),
Host.HubFacts, PeerService.Discovery and runDiscovery in farmserve/peerservice.go, which reruns a failed discovery after the recheck.
A kick dials each online peer of the current status when the record holds any approved peer; the status maps no address to a machine name,
so approval is not checked per peer, and card 10 adds the re-check over open links.
A kick while the previous round of dials still runs is dropped, and the minute's pass covers it.
The gate's cold fixer rewrapped comments in three files; the commit holds the fixed text.
Compile-check lymnet with env -C lymnet go vet ./peerservice ./farmserve.

Reads:
- `lymnet/peerservice/discovery.go`: Discovery, Run, loop.refresh, bind, dialAll: where Kick and the kick pass live.
- `lymnet/farmserve/peerservice.go`: PeerService, RunPeerService's sync loop and runPeerServiceMode, which builds the discovery.
- `lymnet/farmserve/modes.go` lines 67-90: Host, the facts the program hands the modes.
- `lymnet/farmserve/starthost_test.go` lines 30-41: testHost, the host the farm modes run under in tests.

## Batch 09-peer-service-discovers, attempt 2

Attempt 1 exported DistroAddress so farmserve could wire it; the plan names it unexported.
The fix commit renames it back to peerservice's unexported distroAddress, and Discovery reads it when WSLAddress is nil,
as its Listen, Dial, After and Now seams default; runPeerServiceMode leaves WSLAddress unset, and Run's WSL wiring-fault check is gone.
The fix also gofmt-aligned the Lym field in farmserve's testHost.
Compile-check lymnet with env -C lymnet go vet ./peerservice ./farmserve.

Reads:
- `lymnet/peerservice/discovery.go` lines 39-200: Discovery's fields and seams, Kick, Run, kicked and refresh, where WSLAddress defaults to distroAddress
- `lymnet/peerservice/wsl.go`: InWSL and distroAddress
- `lymnet/farmserve/peerservice.go` lines 175-219: runPeerServiceMode, which builds the discovery from Host and runs RunPeerService

## Batch 10-release-link, attempt 1

The link is in lymnet/peerservice/link.go, the release push and receive in release.go, Meeting, ReadMeetings and RecordMeeting in meeting.go.
A Meeting is {Machine, PublicKey, Met, Approves (the peer approves this machine), Linked}, one per machine.
A link ends a peer that sends offer or link frames above one a second after a burst of two; frames queued during a release push are credited.
The peer-service mode takes the operator's home from HOME (os.UserHomeDir), not the passwd entry, so a test's install mirrors no plugin into the real home.
The new farmlive test makes its newer lym by appending bytes to the production build, so both probe the same commit.
Its helper approves before it pins: Approve refuses an offer naming another release key than the machine trusts.
cmd/lym/farm.go is not gofmt-aligned at the Lym field of farmHost; no card of this batch touched it and the card gate passed.

signature change: lymnet/peerservice#Discovery.link: (ctx context.Context, conn *farmwire.Conn, peer peerengine.Offer) error -> (ctx context.Context, conn *farmwire.Conn, peer peerengine.Offer, remote netip.Addr, dialled bool) error (the two-connection tie rule needs which side dialled, and dialling no linked peer needs its address; farmwire.Conn exposes neither)

Reads:
- `lymnet/peerservice/meeting.go`: Meeting, ReadMeetings, RecordMeeting and the record's path
- `lymnet/peerservice/link.go` lines 95-175: Discovery.link: the link frame swap, the meeting record and the one-link-per-peer rule
- `lymnet/peerservice/discovery.go`: Discovery's fields and seams, Kick, Run with ErrInstalled, the dial round
- `lymnet/farmserve/peerservice.go` lines 180-340: the test-only flags, meetOnTestAddresses and runPeerServiceMode with its restart
- `internal/farmlive/peerservice_integration_linux_test.go`: two real peer services over loopback: peerMachine, approve, start and linked

## Batch 11-approve-by-pairing-code, attempt 1

Card 11 added internal/peercli/approve.go: approvePending, approvalText, undeclinedHubs, terminalConfirm, stdioIsTerminal.
runApprove with no token goes to approvePending when the peer is not approved or holds a pending offer; approvedResult builds the shared envelope fields.
`approve --offer` names pinned_release_key when the token's key is pinned; the pending path adds pairing_code, pinned_release_key and release_note.
Card 12 added internal/peercli/join.go: runJoin, joinLacks, joinApprovals, discoversHere; deps gained terminal, confirm and discovers.
joinLacks has no machine-name parameter, so its token-flow lines hold the literal `<this machine>`; runJoin's approvals name the real machine.
The approve command's Long is about 1.3 kB of the 2000-byte cap in cmd/lym/clitree_test.go.
The harness in cli_test.go now has name, asked and answer fields and recordPendingFrom for seeding a pending offer.

Reads:
- `internal/peercli/verbs.go` lines 286-360: runApprove and approvedResult
- `internal/peercli/cli.go` lines 52-100: the deps struct with the terminal, confirm and discovers seams
- `internal/peercli/cli_test.go` lines 40-150: harness, newHarness, recordPendingFrom, pairingOf
- `lymnet/farmserve/unitstarts.go` lines 100-135: UnitStarts.PeerService

## Batch 13-docs-glossary-pattern, attempt 1

Card 13 shortened four PATTERN.md lines as declared, added PATTERN-peer-join and its background, and moved each dropped clause into its background as a rule of its own.
PATTERN.md is now 15636 bytes, 72 over the 15564 headroom line the decision names; the card gate's guard tests passed.
gate-farm.md's Peers section now holds discovery, pending bounds, the pairing code and the token flow as the path off a tailnet.

Reads:
- `docs/gate-farm.md` lines 142-175: the Peers section where discovery, the pairing code and the token flow were written
- `PATTERN.md`: the overview whose four lines were shortened and which gained the peer-join entry
