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
