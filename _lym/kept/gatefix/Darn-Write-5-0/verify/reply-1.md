All reported failures are fixed in commit `3d7d6ee5a`; the change touches comments only.

- `internal/driftengine/doc.go:111` (wrapped break): split into whole sentences.
- `internal/driftengine/judgesnapshot.go:431` and `:433` (wrapped breaks): rewrote the `judgeAskCopies` doc comment, one sentence per line.

`lym gate test --gate darn-write` ran after the edit, before the commit: tier1 and the tier0 guards reported 0 failed.
No failure is left.
