## Batch 01-peer-record-and-policy, attempt 1

New package internal/peerengine (dirs.go, offer.go, record.go, policy.go) holds the record, offer token and policy file.
Dirs has fields Release (lymrelease.Dirs), State and PolicyFile.
Approval has fields Machine, Peer, Token, Hubs, Slots and FarmUser; OfferRequest has Machine, Peer, SSH and Mode.
Approve and the other verbs write the policy inside the record's locked step through writePolicy.
The card gate's lint comments step wants one sentence per comment line.

Reads:
- `internal/lymrelease/trust.go`: Trusted and Trust, the key a machine verifies releases against.
- `internal/lymrelease/key.go`: EncodeKey, ParseKey and StoreKey for release keys.
- `internal/state/state.go` lines 111-188: ReadJSON and UpdateJSON, the locked record read and write.
