## Batch 01-farm-entry, attempt 1

Card 1 landed. The card gate passed in tier0, tier1 and the guard tests; its cold fixer only split comments one sentence per line.
RunEntry takes the serve flags through Options.Args, so the detached server gets the entry's `-test-` flags; the pairing goes to it on a pipe, the slot count as -slots.
farmwire.ForwardReadyLine replaced farmlisten.ForwardReadyLine. The sender's ssh command in gatecli still sends the old echo program and the old -R form; a later card changes both.

Reads:
- `cmd/lym/farm.go`: runFarm's mode switch, farmExitUnknown and farmServeOptions, which a new farm mode extends
- `internal/farmserve/peers.go` lines 31-71: admit's refusal wording for an unapproved peer and an unaccepted origin, which the entry's refusals follow
- `internal/testkit/farmkit/probes.go`: ProbeFlags, Peer and Origin: the policy a test server and entry read
- `internal/farmserve/runsession_integration_linux_test.go` lines 586-639: leaseThrough, runOn, noTree helpers of the farmserve integration tests

## Batch 02-peer-setup-script, attempt 1

Card 2 landed; the card gate passed in tier0, tier1 and the guard tests, before and after the commit.
Its cold fixer only split comment lines.
MakeOffer and every other signature keep their old shape: OfferRequest gained FarmUser, and peercli reads the record again after an offer to see whether the sshd port moved.
The setup script writes every file through printf of a shell.Posix().Quote'd literal, and holds nothing else a peer or operator chose unquoted.
Dirs.Lym is empty in every kit and engine test, so a farm-user change there writes no script; peercli's productionDirs fills it from selfexec.LymBinary.
The farm user's server takes its install through one runuser call that holds the server lock; the script installs lym only when cmp finds it changed.

Reads:
- `internal/peerengine/record.go`: Record, RevokedPeer, Approve, Revoke, withRevokedPorts, SetServing: every locked change of the record, where the revision rises and the script is written
- `internal/peerengine/setup.go`: the script's renderer, SetupPort, dropAppliedRevokes and writeSetupScript
- `internal/peercli/verbs.go`: the verbs' notes: setupNote and farmUserNote end each farm-user note with the script's path
