## Batch 01-parked-ports-by-boot, attempt 1

Card 1 is committed. lymnet is its own Go module, so compile checks run as `go -C lymnet vet ./peerengine`.
Approve now reads the setup records itself (ReadSetupRecords) and returns an error for a malformed one;
dropFreedParks ignores such an error and frees nothing.
A re-approval with a fresh offer token on a farm-user machine is a key change that moves every port of the peer,
so a test that approves a peer twice keeps one token per peer name.
Cards 4, 5 and 9 add the Windows record and read Dirs.SetupRecordDir and Dirs.BootIDFile.

Reads:
- `lymnet/peerengine/record.go`: the record types and the approve, revoke, keep-off and serve verbs, with pinHubs and withRevokedPorts
- `lymnet/peerengine/setuprecord.go`: SetupRecord, ReadSetupRecords, readBoot, parkFreed, dropFreedParks and parkedWayForward
- `lymnet/peerengine/setup.go` lines 225-334: renderSetupScript, whose last step writes the peer setup record

## Batch 02-policy-public-keys, attempt 1

policyOf stores each peer's key as authorizedKey returns it (type and data alone), not as the offer made it:
a raw copy put an offer's trailing option and second line into the policy and so into the root-run setup script,
which TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts refuses. That test's expected policy now holds public_key.
The record itself still holds the raw key.
The authorized-key line format now exists twice: KeyLines (policy.go) and authorizedKeysText (setup.go).
The card that stops the setup script writing authorized_keys should delete authorizedKeysText.
SyncPolicy and HasFarmUser have no production caller yet; peercli still does its own user.Lookup of the farm user.

Reads:
- `lymnet/peerengine/policy.go`: PolicyPeer, policyOf, KeyLines, HasFarmUser, SyncPolicy, writePolicy
- `lymnet/peerengine/setup.go` lines 105-160: shellQuote, authorizedKey, authorizedKeysText, sshdDropInText
- `lymnet/peerengine/setup.go` lines 234-314: renderSetupScript, the peer setup script's steps
- `lymnet/farmserve/modes.go`: mode words, RunMode and its doc, runEntryMode, runKeysMode, serveOptions and the -test- flags
- `lymnet/farmserve/entry_integration_linux_test.go`: entryFlags, the keys mode's test and the entry's test
- `lymnet/testkit/farmkit/probes.go`: PolicyFile, PeerPolicy, ProbeFlags, ProbeFlagsWithPolicy
