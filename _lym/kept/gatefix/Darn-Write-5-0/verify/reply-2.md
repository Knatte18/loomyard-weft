Fixed:

- `internal/beamcli/doc.go:224` and `:225` (wrapped breaks): rewrote the sentence on what a not-yet-started task waits on as three shorter sentences, one per line. Committed as `2b7082094`.

`lym gate test --gate darn-write` was run on the fix; its tier1 and guard tier0 runs reported 0 failed.

Left: nothing.
