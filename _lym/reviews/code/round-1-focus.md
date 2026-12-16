---
round: 1
focus:
  - "internal/gitexec/hostgate.go and internal/hostwait/hostwait.go: does the probe before sleeping a standing wait actually clear the wait on success, and does a failed or slow probe keep the wait without doubling it wrongly or hanging?"
  - "internal/gitrepo/remoterefslock.go and the callers of HoldRemoteRefs (battencli.reconcileRun, ReconcileOrigin, fabricengine.lsRemoteOnce): is the host wait taken before the remote-refs flock on every path, so no host wait sleeps while the lock is held?"
  - "Limits on waits: does every path that reaches awaitHost now carry a limit (no nil limit left, including the flock queue), and does the limit error reach the caller as a reportable error?"
  - "Scope against the decision record: the record's Scope, Decisions and Acceptance sections are empty, so check the diff against the Goal's three ideas only, and look for changes beyond them (cmd/lym/main.go, PATTERN files)."
  - "internal/gitexec/hostgate_integration_test.go, export_test.go and hostwait_test.go: do the tests still exercise what their names say, do they cover the probe-clears-wait case and the lock-ordering case, and are any checks loosened or any test redundant?"
  - "PATTERN-daemon-wakeups.md, PATTERN-pair-remote.md and the doc.go edits: do the declared pattern and doc changes match the code that landed, and do new comments follow the repository's comment conventions?"
  - "Commit messages: do they describe the root cause (standing wait never cleared after the network returned) and any departures from the Goal?"
---

Seed focus derived from the Goal in the decision record and the diff stat. The record's other sections are empty.
