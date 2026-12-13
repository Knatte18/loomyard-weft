Fixed: `TestOverview_RealFilePassesCheck` (long-line on `PATTERN-gitrepo-client-boundary`).
I reworded its `PATTERN.md` entry to fit the 280-character cap, keeping each requirement; the background file is unchanged.
Commit f70f5e795.

`lym gate test ./internal/pattern` and `lym gate test --gate darn-write` both pass.

Left: nothing.
