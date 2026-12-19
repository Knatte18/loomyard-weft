Fixed `TestToldGeometryInvariant_AllowlistOnly` (`internal/battenshed`).

`innerrun_haltquiet.go` reads the driver beat through `internal/shedverbs`, which the import allowlist did not name.
I added `shedverbs` to the list: it derives no path and has no direct `lymcwd` import.
The list's header admits a new entry for a genuine new dependency.
No product code changed.
The `fix:` commit carries a `Loosened-Check` trailer for the widened list.

`lym gate test ./internal/battenshed` and `lym gate test --gate darn-write` both passed.
The gate run lints no comments; the fix changes none.

Nothing left unfixed.
