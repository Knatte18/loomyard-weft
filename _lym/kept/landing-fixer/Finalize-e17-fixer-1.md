verdict: fixed

## Parent changes

## Fixes

- a54f19319 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: lowered the ratchet entries of `internal/boardengine/store.go` to 1298, `internal/loomcli/decision.go` to 2338 and `internal/loomcli/wiring.go` to 1674, and removed the entry of `internal/loomengine/config.go`, now 991 lines and within the cap; the test passes in tier 2.
