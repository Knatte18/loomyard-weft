Fixed:

- `internal/shuttleengine/claudeengine/forecast.go:232`, comment line length: split the over-long line of `refusalUntil`'s doc comment into two sentences, one per line (commit `8b792be42`).

`lym gate test --gate darn-write` afterwards: tier1 (1202 passed) and the tier0 guard (166 passed) both had 0 failed and exit 0.
The worktree is clean.

Left: nothing.
