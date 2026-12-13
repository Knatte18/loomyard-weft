Fixed:

- `TestEnforcement_FabricVocabulary/tree-scan`: `internal/runpusher/start_test.go` spelled the records sibling's directory name in two expected stderr file names.
  The test now takes that name from `fabricengine.RecordsWorktree`, which it already used, and still compares the exact path.

`lym gate test --gate darn-write` passed after the commit.

Left: nothing.
