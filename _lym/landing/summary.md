# Remove kwinplace Snapshot.hasDesktop, which nothing calls

`Snapshot.hasDesktop` in `internal/kwinplace/snapshot.go` lost its last caller when window placement stopped checking that the parent window's desktop appears in the KWin snapshot.
No production code or test calls it, so the reachability test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym/testonlycode_linux_test.go` flagged it.

The change deletes the method.
No test covered it on its own, so no test goes with it.

## Design decisions

- Deleting the method is the fit over moving it into a `_test.go` file or giving it a new caller:
  no test uses it, and placement now resolves the anchor desktop without checking that the desktop exists.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
