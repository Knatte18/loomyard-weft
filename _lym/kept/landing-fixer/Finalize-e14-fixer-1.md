verdict: fixed

## Parent changes

## Fixes

- 00c7410ec: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/gatecli/doc.go` had 1036 lines, one past its ratchet entry of 1035; the task's two-line stays-local sentence is now one line that keeps the same claim (a `--host farm` call, or a hub call with no `--host` and a farm `beam.gate_host`, prints why each tier run stays here), so the file is back at 1035 lines and the test passes in tier 2.
