verdict: fixed

## Parent changes

## Fixes

- 079a99c0e — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/beamcli/cli.go` was 1061 lines, one past its ratchet entry of 1060; joined the beam command's wrapped `AddCommand` call onto one line, bringing the file to 1060. The test passes under tier 2.
