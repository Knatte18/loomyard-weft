verdict: fixed

## Parent changes

## Fixes

- 3b57ff7c3 fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/creelengine/verbs.go` was 1511 lines, past its ratchet entry of 1505. `ReplyWith`'s branch for a reply to mail from another hub moved into `replyOtherHubLocked` in `internal/creelengine/crosshub.go` with no change in behaviour, which brings `verbs.go` down to 1496 lines, and the ratchet entry is lowered to 1496. The test passes in tier 2 and `internal/creelengine` passes in tier 0.
