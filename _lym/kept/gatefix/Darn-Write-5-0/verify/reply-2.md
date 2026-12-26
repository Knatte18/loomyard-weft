Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (commit 04f7dacad):
lowered the ratchet entry of `internal/fabricengine/pushclassified.go` from 1034 to 1031.

Checks after the fix:
`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exit 0 with no failures,
and the file-length test passes when run by name.

Left: nothing.
