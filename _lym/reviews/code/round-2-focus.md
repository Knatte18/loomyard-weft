---
round: 2
focus:
  - "internal/reedengine/downforcekill_integration_test.go, TestDown_ForceKillsHangupImmunePaneChildren: does the test identify the hangup-immune shell independently of the snapshot code Down uses (paneProcessTreePIDsLocked), and would it fail if that shell survived Down or were missing from the snapshot?"
  - "Same test against the removed reedcli step DownForceKillsSighupImmunePaneChildren (internal/reedcli/smoke_test.go at the review base): is every assertion of the removed step, including that the late child had not forked before Down, still held no looser, and does the test's doc comment claim only what it asserts?"
  - "_lym/landing/summary.md: does what it says about the moved force-kill test's assertions and checked pid set match the test as it now stands?"
  - "internal/reedengine/lifecycle.go, the reapExitTimeout doc comment: is it accurate for every reader of the constant, including ReapSession and reapSessionVia in internal/reedengine/overlay.go, which use it as a zero-timeout default without building an engine?"
---
