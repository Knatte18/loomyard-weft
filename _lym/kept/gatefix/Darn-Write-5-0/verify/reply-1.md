Fixed `TestEnforcement_FabricVocabulary/tree-scan` in `lymnet/peerengine/cpushare.go` and `lymnet/peerengine/gaming.go`:
a comment in each contained the fabric-sense phrase "host repo" as a substring of "host reported" or "host reports", so both say "said"/"says" now.
Committed as a `fix:` commit.

`lym gate test ./internal/lymcwd` and `lym gate test --gate darn-write` passed, and `lym loom lint-comments` reported nothing.
No listed failure is left.
