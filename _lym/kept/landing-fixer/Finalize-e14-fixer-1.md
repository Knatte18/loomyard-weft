verdict: fixed

## Parent changes

## Fixes

- 392ae0898 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/reedengine/lifecycle.go` had 1279 lines, one more than its 1278-line ratchet entry. A task commit added the extra line, not the merge. The commit rewords `Status`'s doc comment, which was hard-wrapped at a fixed column, to fit on fewer lines. That brings the file back to 1278 lines and leaves the limit unchanged. The test passes in tier 2.
