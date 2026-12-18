# Reply to report 1

Fixed `TestFarmRunRoute`, which flagged two packages for importing `farmwire`.

- `internal/creelcli/peermail.go` and `lymnet/testkit/netkit/machinemail.go` use `farmwire.PeerMail` only as the letter type for creel's machine mail.
  Neither carries a tier run, the same case as the `lymnet/peerservice/` entry that was already allowed.
- I added `internal/creelcli/` and `lymnet/testkit/netkit/` to the guard's allowlist in `cmd/lym/farmroute_enforcement_test.go`.
  Product code is unchanged.
- Commit: `fix: allow the peer mail packages to import farmwire in the farm route guard`.
- `lym gate test --gate darn-write ./cmd/lym -- -run '^TestFarmRunRoute$'` passes on tier1.

Left alone: I did not run the tier0 and tier1 tests the gate listed as touched but not run.
They are `TestStore_*` in `internal/creelengine`, `TestBridgeSend`, `TestDecodePairing` and the peerservice pairing test.
The report did not list them as failing.
