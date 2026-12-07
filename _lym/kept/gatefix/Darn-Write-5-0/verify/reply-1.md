Fixed `TestStatusEnforcement_NoOutOfAllowlistConsumer`:
added an allowlist row for `internal/planglyph/alphabet.go:pythonModuleHolds`.
It reads `glyph.Glyph.Unit`, which matches the tripwire by name and is no resolve status.
The commit carries a `Loosened-Check:` trailer, and a second commit gofmts the allowlist.

`lym gate test --gate darn-write` passes and the worktree is clean.
No failure left.
