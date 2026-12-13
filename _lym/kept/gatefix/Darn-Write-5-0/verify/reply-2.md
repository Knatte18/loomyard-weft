# Gate fix reply

Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` — `internal/beamcli/dobbydeps.go` was 1306 lines against a ratchet entry of 1305.
The `deps.ArchiveTagExpiry` assignment now joins the multi-assignment above it, with no change in behavior.
Committed as `fix: keep dobbydeps.go within its file-length ratchet`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` report no failures, and `lym loom lint-comments` passes.

Left: nothing.
