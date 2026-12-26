Fixed: `TestOverview_RealFilePassesCheck` (`oversize-background` on `pattern/PATTERN-config-layers.md`).
I removed one sentence, on the walk's renames of old values running with no marker,
which `internal/hubreconcile`'s package doc already states.
The file is now 10233 bytes, under the 10240 cap, and the fix is committed.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both ran with no failed test.

Left: nothing.
