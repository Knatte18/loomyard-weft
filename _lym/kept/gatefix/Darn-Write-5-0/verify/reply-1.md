Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which flagged `internal/gatecli/scope.go` at 1002 lines.

- I moved `cardPackages`, `readCards` and `cardMatches` verbatim into the new `internal/gatecli/scopecards.go`.
- `scope.go` is now 959 lines. The only other change there is the `io/fs` import, which it no longer uses.
- The fix is committed as `fix: split card reading out of scope.go to meet the file-length cap`.

Checks:

- `lym gate test --gate darn-guards` passes: tier0 guard 111 of 111, tier1 guard 3 of 3.
- `lym gate test --gate darn-write` passes: tier1 5680 passed, 0 failed, 9 skipped.
  The gate reports one of the skips as unmet on this machine: `TestNextestJUnitContract` needs `cargo`, which is not on PATH here.
  It is not a failure, and my change did not cause it.

Left alone: nothing from the report.
