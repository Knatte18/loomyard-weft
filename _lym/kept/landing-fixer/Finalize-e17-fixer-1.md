verdict: fixed

## Parent changes

## Fixes

- `0dcad3000` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardcli/cli.go` had 1611 lines, past its 1599-line ratchet entry. The triage record reader closure and `triageStrandSlug` move into the new `internal/boardcli/triagelisting.go` as `triageListing`, called in one line from `cli.go`; one blank line in the same function goes too, which leaves `cli.go` at exactly 1599 lines. The ratchet is unchanged and no check was loosened. The tier-2 gate over `./cmd/lym` and `./internal/boardcli` passes 818 of 818, and the working tree is clean.
