verdict: fixed

## Parent changes

## Fixes

- `0eeb5ac14`: `TestLeaseOfAFarmOfAnotherProtocolIsRefused`, `TestDownReason/AnotherProtocol` and `TestSocket/ALeaseOfAnotherProtocolIsRefused` expected protocol 7, but the task branch raised `farmwire.ProtocolVersion` to 8; they now expect 8.
- `28cb4d07b`: `TestRunFarmFallsBackAndRerunsLocally`'s two shared-build rerun rows listed no `wantPlacements`, which the placement check the parent added indexes per record, so the test panicked; the rows now list the farm attempt's, the local build's and the local rerun's placements.
- `821a1677d`: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed on `internal/gatecli/doc.go` at 1052 lines against its ratchet entry of 1035; as the parent decided (creel #5662), the `# Farm` section moved unchanged into `internal/gatecli/farmdoc.go` as a continued package comment, and doc.go, now 903 lines, leaves the ratchet.
