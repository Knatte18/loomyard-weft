# Gate fix reply

## Fixed

- `internal/reedengine.TestAttachArgv_PreflightOnAKnownGoodSession` (commit 41b0b7f32).
  Commit c629f97dd added the display-only pane option `@lym_warn`,
  and the pre-flight now unsets it on the strand pane, which is one more set-option call.
  The test's expected count goes from `20 + wantShellPins` to `21 + wantShellPins`,
  and its comment now lists the strand pane's four options.
  No assertion was loosened: the count is exact and covers the new call.
  `lym gate test --gate darn-write` tier1 passes after the fix.

## Left, not in the report and not caused by this fix

- `internal/lymcwd.TestEnforcement_BoltDirNameDeclaredOnce` (guard tier0) fails.
  It finds the Bolt directory name spelled outside its declaration at
  `internal/tenting/tenting_test.go:36`, `:38` and `:205`.
  Those lines come from the earlier tenting commits, not from this fix.
