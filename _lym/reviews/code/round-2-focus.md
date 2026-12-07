---
round: 2
focus:
  - "internal/farmlisten tests (relay_test.go, state_test.go, socket_test.go) against farmwire.ProtocolVersion in internal/farmwire/messages.go: does the package pass, and does any other test or file still pin an older protocol number?"
  - "TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime in internal/farmserve/runner_integration_linux_test.go: would it fail if the copy dropped or garbled the report's body?"
  - "crashReportText and copyCrashReportsToOutput in internal/farmserve/runner.go: how do they treat a non-regular match, an open or read failure and a large number of matches, and can any of these hang the runner or lose the run's result?"
  - "The comment in internal/farmwire about the crash reports a RunResult names: does it agree with what the runner does?"
  - "_lym/landing/summary.md: do its claims and its Merge danger door and blast radius hold against the diff, given that RunResult and ProtocolVersion change?"
---
