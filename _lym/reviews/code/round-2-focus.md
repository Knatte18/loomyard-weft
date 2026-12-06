---
round: 2
focus:
  - "internal/reedengine/ownwindow_integration_test.go and any new file split from it: does any test still call t.Skip for an OS reason, or sit in a file Windows compiles though it means something on one OS alone?"
  - "internal/reedengine/windoworderplan_test.go TestOpenOwnWindowLocked: does the table run every row on Windows, with only the unseen-mark option differing by OS?"
  - "internal/reedengine tmuxconf, bar, bindings and ownwindow integration tests and internal/reedcli/cli_integration_test.go: for each tier2 assertion the diff removes against 2e995d350 (parse-error boot, untargeted destroy-unattached, zoom keeps the shell button lit, Alt+Left switch --prev, lit follow click, Resume viewer on the newest own window, cold add booting the Selvage pane), does a test remain that fails when the covered code breaks?"
  - "internal/reedcli/smoke_teardown_test.go and watchdog_integration_test.go: does the diff widen or shrink a limit that exists at the base (sibling-liveness window, remove-and-down cycle count, boot-signal wake window) without a Loosened-Check trailer in the range?"
  - "internal/reedengine/strand.go AddStrandUnless and its tests: does any test pin that the cold-boot value reaches logColdAddAttribution?"
  - "Test expectations in ownwindow_test.go and windoworderplan_test.go: is any expected value computed by the production function it checks?"
---

Focus covers the open design questions from round 1 and the areas any fix touches.
