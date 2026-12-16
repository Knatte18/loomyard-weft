## Batch 01-farm-entry, attempt 1

Card 1 landed. The card gate passed in tier0, tier1 and the guard tests; its cold fixer only split comments one sentence per line.
RunEntry takes the serve flags through Options.Args, so the detached server gets the entry's `-test-` flags; the pairing goes to it on a pipe, the slot count as -slots.
farmwire.ForwardReadyLine replaced farmlisten.ForwardReadyLine. The sender's ssh command in gatecli still sends the old echo program and the old -R form; a later card changes both.

Reads:
- `cmd/lym/farm.go`: runFarm's mode switch, farmExitUnknown and farmServeOptions, which a new farm mode extends
- `internal/farmserve/peers.go` lines 31-71: admit's refusal wording for an unapproved peer and an unaccepted origin, which the entry's refusals follow
- `internal/testkit/farmkit/probes.go`: ProbeFlags, Peer and Origin: the policy a test server and entry read
- `internal/farmserve/runsession_integration_linux_test.go` lines 586-639: leaseThrough, runOn, noTree helpers of the farmserve integration tests
