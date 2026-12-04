verdict: fixed

## Parent changes

## Fixes

- 7ad4ad28b condenses the lint steps section of `internal/gatecli/doc.go` from 16 lines to 8, bringing the file from 1043 lines back to its ratchet entry of 1035 and fixing `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`; every rule the section stated is kept, and the test passes through `lym gate test --tier 2 ./cmd/lym`.
