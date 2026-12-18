# Card 5 — approve-from-pending

**Create:**
- `plan:lymnet/peerengine#ErrTwoPendingOffers` -> `var ErrTwoPendingOffers error`
- `plan:lymnet/peerengine#takePending` -> `func takePending(dirs Dirs, approval Approval) (Offer, error)`
- `plan:lymnet/peerengine#pinWhenTrustingNone` -> `func pinWhenTrustingNone(dirs Dirs, offer Offer) (bool, error)`
- `plan:lymnet/peerengine#approvedPackages` -> `func approvedPackages(record Record) ([]string, error)`
- `plan:lymnet/peerengine#DeclinedHub` -> `type DeclinedHub struct`

**Edit:**
- `lymnet/peerengine#Peer`
- `lymnet/peerengine#Approval`
- `lymnet/peerengine#Approve`
- `lymnet/peerengine#checkOffer`
- `lymnet/peerengine#AcceptedHub`
- `lymnet/peerengine#Start`
- `lymnet/peerengine#LackingRootSteps`
- `lymnet/peerengine_test#TestOfferRoundTripsIntoTheApprovingRecord`
- `lymnet/peerengine_test#TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`
- `lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`
- `lymnet/peerengine/doc.go`

**Delete:**
- `lymnet/peerengine#requireTrust`

**Uses:**
- `plan:lymnet/peerengine#PendingOffers`
- `plan:lymnet/peerengine#RecordPending`
- `plan:lymnet/peerengine#DiscoveryKey`
- `plan:lymnet/peerengine#unmarkKey`
- `plan:lymnet/peerengine#OfferHub`
- `lymnet/peerengine#pinHubs`
- `lymnet/peerengine#RootSteps`
- `lymnet/peerengine#ReadSetupRecords`
- `lymnet/peerengine_test#machineDirs`
- `lymnet/peerengine_test#offerToken`

**After:**
- `2-offer-public-data`
- `4-pending-store`

**Intent:** D13's engine side: an approval takes the pending offer, pins the peer's release key only on a machine that trusts none, accepts an offer with no release key, and records each hub's OS packages with the hub (D9, D13).

`Approval` gains `Pending bool` and `PendingDigest string`: with no token and `Pending` set, `takePending` takes the one pending offer of the peer whose `PendingOffer.Digest` is `PendingDigest`, the whole offer the operator was shown.
No pending offer of that machine is refused naming `lym peer offer <this machine>` there with `--offer`; two pending offers of that machine return `ErrTwoPendingOffers`, whose text names the way forward: `--offer` with a fresh `lym peer offer` token from the other machine, made with `--ssh` where that machine is a WSL distribution;
a `PendingDigest` that the one pending offer of the machine does not hash to, as when a newer offer of the same key but another release key, hub, package or destination replaced the shown one, is refused naming the verb again, which shows the newer offer's code; an offer under another key is a second pending entry, which `ErrTwoPendingOffers` handles.
Without `Pending`, an approval with no token changes only hubs and slots, as today; its refusal of a peer that is not approved stays, now a wiring guard no verb reaches, since `lym peer approve` routes an unapproved peer to the pending path (card 11).
A pending offer approved is removed from the store with every other of that machine and key, and `Approve` removes the peer's key mark through `unmarkKey`, so an approved peer's key stays past the mark cap.
`Approve` runs `checkOffer` on the pending offer as on a token's, and `checkOffer` calls `checkPackages` (card 2), so a pending offer read back from the store is checked as a token is.

`Approve` no longer refuses on a machine that trusts no key: `requireTrust` loses its last caller and is deleted (card 2 took it out of `MakeOffer`); `Approve` reads `lymrelease.Trusted` itself.
The trust rules are:
`checkOffer` compares release keys only when this machine trusts a key and the offer names one, and refuses one naming another key as today;
a machine that trusts a key approves an offer with no key, and the offering machine pins on its own yes;
a machine that trusts none and an offer naming a key: `pinWhenTrustingNone` pins it through `lymrelease.WritePin` with the offer's machine as `Pin.Machine`, after the record's update succeeded, and reports that it pinned;
a pin that fails after the record changed is returned naming `lym machine release trust <peer> <key>`, the command that pins the same key, since the approval itself stands;
neither trusting: the approval goes through and pins nothing.
A machine trusts none when `lymrelease.Trusted` reports false, which holds only with neither a pin nor a key of its own, so a hub machine never replaces its own trust root.
The verb reads `lymrelease.Trusted` before and after to say what happened (card 11).
`checkOffer` keeps its refusal of a token naming another machine and of a hostless destination.

`AcceptedHub` gains `Packages []string` (`json:"packages,omitempty"`): an approval with a token or a pending offer records, for each origin it accepts, the packages the offer's `OfferHub` of that origin names; a kept hub with no new offer keeps its packages; an origin the offer does not list records none.
`Approve` sets them on the hubs `pinHubs` returns, so `pinHubs` keeps its signature and its port rule.
`Peer` gains `Declined []DeclinedHub` (`json:"declined,omitempty"`), `DeclinedHub` an `Origin` and the `Packages` the offer named: an approval whose `--hubs` leaves out an offered origin records it there, on every path, so the operator's no to a hub holds, and card 8's `needsApproval` treats a declined origin as answered until its packages change.
`Approve` derives the declined hubs on every path: for a pending offer or a token's, each origin of the offer the approved hubs leave out, with the packages the offer named; for a hubs-and-slots change, each accepted hub it drops, with that `AcceptedHub.Packages`.
An approval of an origin on any path removes it from `Declined`.
`approvedPackages` returns the sorted union of every approved peer's hubs' packages, and refuses, naming the peer and hub and the way forward `lym peer approve <peer>` with a fresh offer, any name `packageNamePattern` rejects, since the record may have been written by another route and the names reach a root script.
`Start` hands the union to `WriteRootSteps` as `RootSteps.Packages` and returns that refusal, writing no script, and `LackingRootSteps` names the peer setup script when dpkg's status lacks one of them as for a base package; so the root step runs again only for a package a hub added after approval.
The policy carries the packages with each hub, which every reader decodes and ignores.

Bound: an approval grants only what the operator named or was shown; a pending offer under an approved peer's name with another key never changes that peer's entry until its own approval.

Tests, tier0, about 0.3 s together:
`TestOfferRoundTripsIntoTheApprovingRecord`: the row that wanted a machine trusting no key refused now wants its approval to succeed and pin the offer's key (`lymrelease.ReadPin` names it, `Pin.Machine` the peer), with an offer of no key it pins nothing;
a machine trusting its own key approves an offer naming that key and `ReadPin` then reports no pin, so a trusting machine never pins; a machine trusting a key approves an offer of no key;
new rows: an approval with `Pending` takes the recorded offer, records its hubs' packages, and leaves the store empty for that machine; two pending offers of one machine are `ErrTwoPendingOffers` naming `--offer`, with the record unchanged;
an approval whose `PendingDigest` is that of an offer since replaced by one of the same machine and key but another release key, or another hub, is refused with the record, the store and the pin unchanged;
an approval with `--hubs` naming one of two offered hubs records the other as declined, naming its origin and packages;
a hubs-and-slots change of an approved peer that drops one of two accepted hubs lists it in `Declined` with its packages;
a pending offer with another key under an approved peer's name leaves the peer's entry and the policy unchanged until approved.
`TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`: a key of a peer approved from its pending offer stays after 257 more marks.
`TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`: a record whose approved hub names `libssl-dev`, beside a peer setup record at `PeerSetupRevision` and the recorded port and a dpkg status holding the base packages alone, names the peer setup script lacking, which without the hub's package names nothing; the written script installs `libssl-dev`;
a record whose approved hub names `git;reboot`, decoded from literal JSON, makes `Start` refuse naming the peer and hub and write no script.

`doc.go` says how an approval treats trust, the pending offer and the packages.

**ImpactSummary:** Approve's trust rule and two Approval fields change, read by peercli's approve, farmkit's setPeers and peerengine's tests; requireTrust goes with its last caller; the record and policy gain per-hub packages that Start passes to the root step, and the record gains each peer's declined hubs.
