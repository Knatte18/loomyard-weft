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
