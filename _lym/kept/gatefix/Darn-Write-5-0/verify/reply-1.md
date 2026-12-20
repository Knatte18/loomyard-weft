# Gate fixer reply

No source change and no commit: the listed failure is not caused by the diff, which changes one integration test file under `internal/runpusher`.

## `cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`

- **On the farm machine `septim`:** `lym gate test --gate darn-guards` reproduces the failure.
  Package loading reads `/srv/lf/gocache/e3/e3b0c442…-d` (named after the hash of empty content) and fails to parse it for `tree_sitter_typescript`.
- **On the local host:** `lym gate test --gate darn-guards --host local` passes on the same tree.
- **Writer's gate:** `lym gate test --gate darn-write` exits 0, with its results carried from earlier passes of this tree.

**Left for the parent:** the likely cause is an empty or damaged Go build-cache entry on `septim`, which a source change cannot fix.
A guard run placed there may fail again until that cache is cleared.
