The listed failures are fixed in commit `0dea72258`, but `lym gate test --gate darn-write` still fails on a cost budget finding the report does not list.

## Fixed

- **PR-Review tests in `internal/landingshed`, including those past the report's cut-off:** the tmux recordings in `internal/testkit/tmuxrec/testdata` still held the removed `shim` tenting button.
  They are re-recorded from real tmux, which also clears the same failures in `internal/loomcli` and `internal/testkit/tmuxrec`.
- **`TestToldGeometryInvariant_AllowlistOnly` in `internal/shuttleengines`:** removed the stale `internal/tenting` allowlist entry and its mention in the file header.

## Left

- **Cost budget finding, tier1 `internal/hardencli`:** processes 340 against 334.8 allowed (baseline 279), git calls 339 against 333.6 allowed (baseline 278).
  My commit changes nothing in that package.
  I have not established whether the earlier change or a missing parent landing causes it.
  Clearing it means cutting that package's tests or raising its baseline with a stated reason.

## Not run

- The gate says it did not run these edited tier0 tests in `cmd/lym`: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` and `TestShuttleStop_RemoveStrandOnlyInAllowedPackages`.
  My commit does not touch them.
