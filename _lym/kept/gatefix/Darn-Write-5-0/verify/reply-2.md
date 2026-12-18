Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` reported three ratchet entries above their files' lengths.
In `cmd/lym/filelength_test.go` I lowered `internal/beamcli/dobbydeps.go` to 1238, `internal/driftengine/verify.go` to 1314 and `internal/loomcli/wiring.go` to 1651.
No product code changed. The fix is committed as `fix: lower three file-length ratchet entries to the files' current lengths`.

Checks run:
- `lym gate test --gate darn-guards` passed.
- `lym gate test --gate darn-write` passed.

Left: nothing. The worktree is clean.
