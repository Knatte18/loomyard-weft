# Gate fix reply

Fixed: the `./cmd/lym` build failure in `internal/cleanupcli/segments.go`.
`Board.Prune` now returns a `boardengine.PruneResult`, so the cleanup board segment reads `pruned.Removed`.
Its `"removed"` output stays the same as before.
Committed as 803c0d186.

`lym gate test --gate darn-write` now passes: tier1 3108/3108 and tier0 206/206.

Left: nothing.
