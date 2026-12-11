---
round: 2
focus:
  - "internal/kwinplace/busreport.go openSessionBusReports and its caller in internal/kwinplace/runner.go runLocked: does every step of opening the session bus (dial, Auth, Hello, Export) have a time bound and honor ctx cancellation, so that a bus that accepts the socket but never answers cannot hold the per-user script lock indefinitely, and does a failed or timed-out open fall back to the journal and close the connection?"
  - "internal/kwinplace/runner.go readReport and internal/kwinplace/runner_test.go TestRunner_ScriptRuns: with a bus channel open and an unreadable journal, does a test exercise the branch that drops the journal while the run keeps polling the bus, and when the bus report never arrives does the returned error name the journal cause while errors.Is(err, ErrScriptTimeout) still holds?"
  - "internal/kwinplace/runner_test.go recordedReports and the production reportInbox (Report and lines): does a tier0 test run the real reportInbox over a recording whose source file names it as a session-bus stand-in?"
---

Focus targets the code touched by the round-1 fixes.
