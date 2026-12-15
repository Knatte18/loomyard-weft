# Card 1 — peer-record-and-policy

**Create:**
- `internal/peerengine/doc.go`
- `plan:internal/lymdirs#PeersDirName` -> `const PeersDirName = "peers"`
- `plan:internal/lymdirs#PeerRecordName` -> `const PeerRecordName = "peers.json"`
- `plan:internal/lymdirs#PeerKeyPrefix` -> `const PeerKeyPrefix = "peer-"`
- `plan:internal/lymdirs#PeerPortFirst` -> `const PeerPortFirst = 42100`
- `plan:internal/lymdirs#PeerPortLast` -> `const PeerPortLast = 42999`
- `plan:internal/lymdirs#FarmPolicyDir` -> `const FarmPolicyDir = "/var/lib/lymfarm-policy"`
- `plan:internal/lymdirs#FarmPolicyFileName` -> `const FarmPolicyFileName = "policy.json"`
- `plan:internal/peerengine#Mode` -> `type Mode string`
- `plan:internal/peerengine#ModeFarmUser` -> `const ModeFarmUser Mode = "farm-user"`
- `plan:internal/peerengine#ModeOwnUser` -> `const ModeOwnUser Mode = "own-user"`
- `plan:internal/peerengine#ModeNone` -> `const ModeNone Mode = "none"`
- `plan:internal/peerengine#Dirs` -> `type Dirs struct`
- `plan:internal/peerengine#UserDirs` -> `func UserDirs() (Dirs, error)`
- `plan:internal/peerengine#Dirs.RecordPath` -> `func (d Dirs) RecordPath() string`
- `plan:internal/peerengine#AcceptedHub` -> `type AcceptedHub struct`
- `plan:internal/peerengine#Peer` -> `type Peer struct`
- `plan:internal/peerengine#RevokedPeer` -> `type RevokedPeer struct`
- `plan:internal/peerengine#Record` -> `type Record struct`
- `plan:internal/peerengine#ReadRecord` -> `func ReadRecord(dirs Dirs) (Record, error)`
- `plan:internal/peerengine#Offer` -> `type Offer struct`
- `plan:internal/peerengine#OfferRequest` -> `type OfferRequest struct`
- `plan:internal/peerengine#MakeOffer` -> `func MakeOffer(dirs Dirs, request OfferRequest) (string, error)`
- `plan:internal/peerengine#ReadOffer` -> `func ReadOffer(token string) (Offer, error)`
- `plan:internal/peerengine#Approval` -> `type Approval struct`
- `plan:internal/peerengine#Approve` -> `func Approve(dirs Dirs, approval Approval) (Record, PolicyWrite, error)`
- `plan:internal/peerengine#Revoke` -> `func Revoke(dirs Dirs, peer string, farmUser bool) (Record, PolicyWrite, error)`
- `plan:internal/peerengine#SetServing` -> `func SetServing(dirs Dirs, on bool, mode Mode, farmUser bool) (Record, PolicyWrite, error)`
- `plan:internal/peerengine#PolicyWrite` -> `type PolicyWrite int`
- `plan:internal/peerengine#PolicyWritten` -> `const PolicyWritten PolicyWrite = iota`
- `plan:internal/peerengine#PolicyInRecord` -> `const PolicyInRecord PolicyWrite = 1`
- `plan:internal/peerengine#PolicyAwaitsSetup` -> `const PolicyAwaitsSetup PolicyWrite = 2`
- `plan:internal/peerengine#PolicyNone` -> `const PolicyNone PolicyWrite = 3`
- `plan:internal/peerengine#Policy` -> `type Policy struct`
- `plan:internal/peerengine#PolicyPeer` -> `type PolicyPeer struct`
- `plan:internal/peerengine#ReadPolicy` -> `func ReadPolicy(path string) (Policy, error)`
- `plan:internal/peerengine#Policy.Accepts` -> `func (p Policy) Accepts(peer string) (PolicyPeer, bool)`
- `plan:internal/peerengine#TestOfferRoundTripsIntoTheApprovingRecord` -> `func TestOfferRoundTripsIntoTheApprovingRecord(t *testing.T)`
- `plan:internal/peerengine#TestPolicyFileFollowsEveryChange` -> `func TestPolicyFileFollowsEveryChange(t *testing.T)`

**Edit:**
- `go.mod`

**Extends:**
- `internal/lymdirs/doc.go`

**Uses:**
- `internal/lymrelease#Trusted`
- `internal/lymrelease#UserDirs`
- `internal/standalonestate#UserStateDir`

**Intent:**
A new engine package `internal/peerengine` holds the machine-wide peer record of D1, the offer token of D2 and the policy file of D4.
`doc.go` documents only this package.

Names, all in `internal/lymdirs` per `PATTERN-lym-files`:
the record is `PeerRecordName` in `PeersDirName` under the per-user lym state directory;
this machine's key for a peer is `PeerKeyPrefix<machine>` in the credential directory, `CredentialDirName`, with the public half beside it as `.pub`;
the loopback ports pinned for accepted hubs come from `PeerPortFirst` to `PeerPortLast`;
the farm-user policy file is `FarmPolicyFileName` in `FarmPolicyDir`, a directory the peer setup script makes (peer-ssh-entry-link builds that script).

`Dirs` holds the release directories (`lymrelease.Dirs`, whose `Credential` holds the keys), the state directory and the policy file's path;
`UserDirs` returns production's from `lymrelease.UserDirs`, `standalonestate.UserStateDir` and the lymdirs policy path; `Dirs.RecordPath` is the record's path, which `ReadRecord` and the record's writers read it at.
The package imports no `farmwire`, so the farm route's allowed importers (`PATTERN-gate-farm`) stay as they are.

`Record` is written and read only through `internal/state` (`UpdateJSON` under its lock, `ReadJSON`), so an unknown key is never refused (`PATTERN-tolerant-records`); a missing record reads as the zero `Record`.
It holds `ServingOff bool` (`serving_off`, zero meaning this machine serves), the `Mode` `serve on --own-user` recorded (empty until then), `Peers []Peer` and `Revoked []RevokedPeer`.
`Peer` holds the peer's name, its SSH destination from its offer (empty when it takes no inbound connection), the peer's public key and serving mode from its offer,
the file name of this machine's key for it, the hubs this machine accepts from it as `[]AcceptedHub` (`origin` and the pinned `port`) and `slots`, 1 when `--slots` is not given.
A peer listed in `Peers` is approved; `Revoke` removes it.
`RevokedPeer` keeps a revoked peer's name and pinned ports on a farm-user machine, so no port of it is pinned for another peer until the peer setup script reruns (that script clears the entry; peer-ssh-entry-link builds it).
Ports are pinned lowest-free from the range, distinct across every peer and every revoked entry.
A range with no free port refuses the approval, naming `lym peer revoke` of an unused peer as the way forward, and on a farm-user machine also a run of the peer setup script there, since only that run frees the ports of a revoked peer.

`MakeOffer` makes this machine's key for the peer when none exists (ed25519 through `golang.org/x/crypto/ssh`, private half mode 0600 in the credential directory), then returns the token:
`lympeer1.` and the base64url JSON of `Offer` — this machine's name, its public key for that peer in authorized-keys form, its SSH destination (`OfferRequest.SSH`, empty for none), the release key it trusts in standard base64 and its `Mode`.
`go.mod` moves `golang.org/x/crypto` from indirect to direct.
`ReadOffer` refuses a token of another prefix or one that does not decode, naming a fresh `lym peer offer <this machine>` on the other machine as the way forward.

`Approve` takes an `Approval` (peer name, token or none, accepted hub origins, slots, whether this machine is a farm-user machine) and records the peer under the record's lock:
it refuses a token whose `Offer.Machine` is another than the peer named, naming approving under the token's machine name, or a fresh `lym peer offer <this machine>` on the intended peer, as the way forward;
it refuses, naming `lym machine release trust`, on a machine `lymrelease.Trusted` reports as trusting no key;
it refuses a token whose release key differs from the key `lymrelease.Trusted` returns (the pin, or the own key with no pin), naming both keys and, as the way forward, `lym machine release trust` on the machine that trusts the other key, then a fresh `lym peer offer` from the peer, since the old token keeps its key;
it makes this machine's key for that peer when `MakeOffer` did not already;
a re-approval of a recorded peer without a token keeps its key and offer and replaces its hubs and slots;
a first approval with no token refuses, naming `lym peer offer <this machine>` on the peer and `--offer`.
`MakeOffer` refuses the same no-release-key case.

`Policy` is the file D4 names: `serving_off`, and per approved peer a `PolicyPeer` with its name, accepted hubs with ports and slot cap.
Its JSON names are the record's own, so on an own-user machine `ReadPolicy` reads the D1 record itself as the policy.
`ReadPolicy` of a missing or unreadable file returns the zero `Policy`, which approves no peer, with the read error for a file that exists but does not decode; `Policy.Accepts` returns a peer's entry.
Every verb that changes the record (`Approve`, `Revoke`, `SetServing`) rewrites the policy in the same locked step and reports how as `PolicyWrite`:
`PolicyInRecord` on an own-user machine, where the record is the policy;
`PolicyWritten` when `Dirs.PolicyFile`'s directory exists, the whole policy written from the record atomically, mode 0644 so the farm user may read it;
`PolicyAwaitsSetup` when that directory does not exist yet on a farm-user machine, the record alone taking the change;
`PolicyNone` on a machine that is neither farm-user nor own-user, which only sends runs: the record alone changes, no policy file is written and no setup script is named.
`Approve`'s `Approval`, `Revoke` and `SetServing` all take the farm-user fact; the own-user fact is the record's `Mode` as the call leaves it, so `SetServing(on, ModeOwnUser, …)` counts as own-user.
On a farm-user machine the CLI then names a run of the peer setup script followed by the same verb again as the way forward: the rerun finds the directory and writes the whole policy from the record, so no earlier change is lost.
`Revoke` moves the peer's ports to `Revoked` only when `farmUser` is set; it never touches `authorized_keys`, which the CLI's message names.
`SetServing` records `serve on|off` and, for `serve on --own-user`, `ModeOwnUser`; `serve off` keeps the mode.

Tests, tier0, under temporary directories with a stand-in release key written through `lymrelease`:
`TestOfferRoundTripsIntoTheApprovingRecord` pins D2's criterion: machine A's offer approved on machine B lands as B's record entry with A's name, public key, destination and mode, and B made its own key file;
a token naming another release key is refused and leaves B's record without the peer; a machine trusting no key refuses both verbs; a token for another machine name is refused.
`TestPolicyFileFollowsEveryChange`: an approval with two hubs writes a policy naming both with distinct ports from the range and slot cap 1; a second peer's ports differ from the first's;
`serve off` sets `serving_off`; a revoke drops the peer from the policy and, as a farm-user machine, keeps its ports out of a later approval;
a missing policy file reads as approving no peer; with no policy directory the result is `PolicyAwaitsSetup` and the record still changes, and the same verb after the directory exists writes a policy holding the earlier change;
`ReadPolicy` of the record's own path, as an own-user machine reads it, accepts the approved peer for its hubs;
a verb on a machine that is neither farm-user nor own-user returns `PolicyNone` and writes no policy file.
Together they add about 1 second to one tier0 run.

**ImpactSummary:** go.mod only promotes an already-required module to direct; everything else is a new package and new lymdirs names with no existing caller.
