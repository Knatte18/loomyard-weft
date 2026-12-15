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

## Batch 02-farm-peers-key, attempt 1

New package internal/peercli (doc.go, cli.go, verbs.go, list.go) holds the lym peer subtree over a deps value.
Deps fields: dirs, machine, farmUser, inTent, strandName and hubFarm; hubFarm returns a hubFarm with Peers and SSH.
gateslot gained FarmPeersKey, FarmPeersKeyName and FarmSSHKeyName; Config.Farm.Peers holds gate.farm.peers.
A new CLI module also needs its name in root.Long in cmd/lym/main.go and an entry in excludedModules in cmd/lym/sandbox_coverage_test.go.
The card gate's lint comments step wants one sentence per comment line.
peercli matches gate.farm.ssh to a peer lexically through destinationParts, with port 22 as the default.

Reads:
- `internal/gateslot/config.go` lines 108-160: FarmConfig and farmFile, where a farm key is declared.
- `internal/gateslot/config.go` lines 505-545: the farm key checks in LoadConfig and the Config build.
- `internal/gateslot/keynames.go`: the gate.yaml key constants and the key-name helpers.
- `internal/machinecli/cli.go` lines 186-210: the cobra group, audience annotation and ShouldAbort pattern a CLI module follows.
- `cmd/lym/main.go` lines 300-345: root.AddCommand list where a module is mounted.
