Fixed `TestToldGeometryInvariant_AllowlistOnly` in `internal/loomshed`.
`verifygate.go` imports `internal/notebooklint`, which takes the worktree as an argument and imports no `lymcwd`.
I added it to `loomshedAllowedImports` in `internal/loomshed/seam_enforcement_test.go` and committed the change.
`lym gate test --gate darn-write` passes in tier1 and tier0, and nothing is left uncommitted.
