# Card 4 — pending-store

**Create:**
- `plan:lymnet/netdirs#PeerPendingName` -> `const PeerPendingName = "pending.json"`
- `plan:lymnet/peerengine#PendingOffer` -> `type PendingOffer struct`
- `plan:lymnet/peerengine#MarkedKey` -> `type MarkedKey struct`
- `plan:lymnet/peerengine#Pending` -> `type Pending struct`
- `plan:lymnet/peerengine#PendingSource` -> `type PendingSource struct`
- `plan:lymnet/peerengine#PendingOffer.Digest` -> `func (p PendingOffer) Digest() (string, error)`
- `plan:lymnet/peerengine#ErrPendingFull` -> `var ErrPendingFull error`
- `plan:lymnet/peerengine#pendingCap` -> `const pendingCap = 64`
- `plan:lymnet/peerengine#sourceCap` -> `const sourceCap = 8`
- `plan:lymnet/peerengine#markedCap` -> `const markedCap = 256`
- `plan:lymnet/peerengine#pendingExpiry` -> `const pendingExpiry = 7 * 24 * time.Hour`
- `plan:lymnet/peerengine#Dirs.PendingPath` -> `func (d Dirs) PendingPath() string`
- `plan:lymnet/peerengine#RecordPending` -> `func RecordPending(dirs Dirs, offer Offer, source PendingSource, now time.Time) error`
- `plan:lymnet/peerengine#PendingOffers` -> `func PendingOffers(dirs Dirs, machine string, now time.Time) ([]PendingOffer, error)`
- `plan:lymnet/peerengine#DiscoveryKey` -> `func DiscoveryKey(dirs Dirs, peer string, now time.Time) (string, error)`
- `plan:lymnet/peerengine#unmarkKey` -> `func unmarkKey(dirs Dirs, peer string) error`
- `plan:lymnet/peerengine#dropMarkedPastCap` -> `func dropMarkedPastCap(dirs Dirs, pending Pending) (Pending, error)`
- `plan:lymnet/peerengine_test#TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys` -> `func TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys(t *testing.T)`

**Edit:**
- `lymnet/peerengine#MakeOffer`
- `lymnet/peerengine/doc.go`
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `lymnet/peerengine#ensurePeerKey`
- `lymnet/peerengine#validateMachineName`
- `lymnet/peerengine#Dirs.KeyPath`
- `lymnet/peerengine_test#machineDirs`
- `plan:lymnet/peerengine#BuildOffer`

**After:**
- `2-offer-public-data`

**Intent:** D12's pending store: the offers discovery exchanged, held apart from the record, so a pending offer grants nothing and never changes an approved peer's entry.

The store is `Pending`, one JSON file at `Dirs.PendingPath()`, `netdirs.PeerPendingName` in the peers directory, read and written through `lymnet/internal/records` under a lock beside it, as the record is.
`Pending` holds `Offers []PendingOffer` and `Marked []MarkedKey`.
`PendingOffer` holds the `Offer`, its `Source` (the address it came from) and `Exchanged`, when it was last exchanged.
`PendingOffer.Digest` returns the hex SHA-256 of the JSON of the `Offer` field alone, never its `Source` or `Exchanged`, which each re-exchange changes, the one value that names the whole offer an operator was shown, so a newer offer of the same machine and key under another release key, hub, package or destination has another digest.
`MarkedKey` holds the peer's name and `Marked`, when discovery made the key.
`PendingSource` holds `Address` and `Shared`, true in a WSL distribution, where every offer comes from the Windows host's one address.

`RecordPending`, under the lock, first drops every offer exchanged more than `pendingExpiry` before `now`, then:
an offer of the same machine and public key is replaced, keeping its place, with the new source and time;
off a shared source, an address holding `sourceCap` offers loses its own oldest; a store holding `pendingCap` offers drops the oldest of the same address when that address holds one, and otherwise returns `ErrPendingFull`, so no address evicts another's offer;
`ErrPendingFull`'s text names the way past a full store, D12's token flow: `lym peer offer <this machine> --ssh …` on the other machine and `lym peer approve <machine> --offer <token>` here;
from a shared source only `pendingCap` holds, and the oldest offer goes.
An offer that expires or that a cap pushes out leaves its peer's key, since the other machine may have approved it already.
`PendingOffers` returns the unexpired offers naming the machine, oldest first.
`DiscoveryKey` returns this machine's public key for the peer, making it through `ensurePeerKey` and recording a `MarkedKey` when the key file at `KeyPath` did not exist; a key that existed carries no mark.
Discovery calls it before `BuildOffer`, which then reuses the key the file holds (card 8).
Past `markedCap` marks, `dropMarkedPastCap` removes the oldest marked key whose peer has no pending offer: its private and public key files, its lock file (`KeyPath(peer)` plus the lock suffix `ensurePeerKey` uses, taken first) and its mark.
`MakeOffer` removes the peer's mark through `unmarkKey`, since a handed-out token's key must stay; card 5 has `Approve` do the same.
The clock is the caller's `now`, so no test waits out a day.

Bound: the store grants nothing; only `Approve` reads it into the record (card 5), and a removed key is one no approval and no token used.

Test, tier0, about 0.3 s: `TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`, rows over `machineDirs` and offers built with `BuildOffer` for fresh machine names, with literal times;
before an offer is recorded, the row calls `DiscoveryKey` for its machine, as discovery does, so this machine holds a key file for each offering peer:
a newer offer of the same machine and key replaces the older; a ninth offer from one address drops that address's oldest and leaves the dropped peer's key file; with 64 offers from eight addresses, an offer from a ninth address is `ErrPendingFull` naming `--offer`, and every held offer stays; a shared source holding 64 drops its oldest for a 65th;
an offer exchanged eight days before `now` is gone and its peer's key file stays;
257 keys made by `DiscoveryKey` drop the oldest one with no pending offer, with no file named for that peer left in the credential directory, and keep a marked key that has a pending offer;
a key `MakeOffer` handed out for a peer before 257 more marks stays.

`doc.go` describes the store, its caps and the marks; the lym-files background's list of the peers directory's files gains `netdirs.PeerPendingName` and its lock.

**ImpactSummary:** A new store file beside the record with its own lock; MakeOffer gains one unmark step; no existing reader changes.
