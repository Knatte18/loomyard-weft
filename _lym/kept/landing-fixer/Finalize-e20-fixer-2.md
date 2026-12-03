verdict: fixed

## Parent changes

## Fixes

- b1faf62e3 — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-gate-farm` entry in `PATTERN.md` was 282 characters, over the 280 cap, after "modules" became "dependencies"; "stays in RAM and loopback-only" now reads "stays in RAM, loopback-only", and the test passes in tier 2.
- 3b698c266 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/gatecli/doc.go` grew to 1043 lines, past its ratchet entry of 1035, with the branch's .NET farm and child-token text; eight pairs of sentences now read as one sentence each with every rule kept, the file is 1035 lines, and the test passes in tier 2.
