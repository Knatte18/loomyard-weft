# Gate fix reply

Fixed: `TestToldGeometryInvariant_AllowlistOnly` in `internal/dobbyengine`.
`tenterbudget.go` imports `internal/tenting` for `ParseStartLabel`, and the allowlist did not list it.
I added the entry to the allowlist, with a `Loosened-Check:` trailer on the `fix:` commit.
The package derives no path through the import, and neither `internal/lymcwd` nor a CLI package is imported.
No product code changed.

Left: none.

`lym gate test --gate darn-write` exits 0 with 0 failed.
It does not cover 2 tests skipped both on the farm and on this machine for a missing program or capability
(the first it names is `TestNextestJUnitContract`, since `cargo` is not on PATH).
