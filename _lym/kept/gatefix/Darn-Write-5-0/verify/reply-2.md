Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` reported `internal/beamcli/dobbydeps.go` at 1239 lines against its ratchet entry of 1238.

The fix drops the local `relay := programs.relay` in `hubDobbyDepsStarting` and uses `programs.relay` at its nine call sites. The file is now 1238 lines, the ratchet entry is unchanged, and no behaviour changed.

Two commits, `fix: cut dobbydeps.go back under its file-length ratchet` and `fix: restore gofmt spacing in dobbydeps.go`. The second repairs spacing my first edits broke.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass. The worktree is clean.

Left: nothing.
