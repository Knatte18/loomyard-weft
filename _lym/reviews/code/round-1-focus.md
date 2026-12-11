---
round: 1
focus:
  - "internal/kwinplace/busreport.go and runner.go: does the bus export, unique-name hand-off and fallback to the journal behave as the decision record asks (journal stays fallback only when bus connection or export fails)? Check connection/name/handler lifecycle, closing on every exit path, and concurrency between the bus handler and the run's wait."
  - "internal/kwinplace/apply.js, arm.js, query.js and scripts.go: does each script report through callDBus with the injected unique name, and do the three scripts stay consistent with each other and with how the Go side parses marker lines? Check that script substitution and escaping of the bus name are correct."
  - "runner.go unreadable-journal detection: when the bus channel is unavailable and the user journal cannot be read, does the run fail at once with a clear reason rather than timing out? Check the detection is not a false positive on machines where the journal works today."
  - "runner_test.go, scripts_test.go, contract_test.go and the domain-user-journal recording: do the tests still exercise what they claim, with the bus path and fallback path both covered, and is the live-only contract change sound? Also the unrelated shedverbs/loopwait_test.go edit: is it in scope?"
  - "go.mod/go.sum and doc.go/report.go: is the godbus dependency change minimal and the package doc updated to match the new back channel?"
---

Seed focus for the D-Bus back channel change (issue #445).
