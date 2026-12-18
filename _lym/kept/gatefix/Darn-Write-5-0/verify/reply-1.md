Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/loomcli/landingdeps.go` was 1180 lines against a ratchet entry of 1160.

- Moved `pauseCovered`, `parentLockDeps`, `holdsParentLock` and `loopLockOwner` unchanged into the new `internal/loomcli/landingparentlock.go`. `landingdeps.go` is now 1061 lines.
- Lowered the ratchet entry in `cmd/lym/filelength_test.go` to 1061, because the guard also requires an entry to match the file's length.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass, and `lym loom lint-comments` reports ok. I left no failures unfixed.
