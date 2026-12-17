---
round: 2
focus:
  - "internal/tendercli/deps.go `revivePending`, with creel's journal entries in internal/creelengine: tender now sends an orch both injects and, from `tellParent` in internal/tendercli/stopped.go, mail. Settle whether every reader of creel's log that serves the orch revive still gives the right answer after a stopped notice has been mailed to that orch."
  - "internal/tendercli/stopped.go `tellParent` and the orch lookup it uses in internal/orchcli/notify.go: settle which orch receives a stopped notice for a task pair, a beam member and a beam's own session, including when the nearest orch is held but reads down, and whether `parent_told` reports it truthfully."
  - "internal/tenderengine/stopped.go `sendStop` and `stateWayOut`: for each cause of a refused send and each session state, settle whether the step the report and the mail name actually clears that stop, and whether it is addressed to the one who can take it (the orch or the operator). Compare the text with _lym/landing/summary.md and internal/tenderengine/doc.go."
  - "internal/tendercli/stopped.go `tellParent`: settle what text of a stop reason ends up in the mail, and whether the way out stays readable."
  - "internal/tendercli/stopped_integration_test.go and the callers of `reviveAndTell`: settle whether a test fails when a revive stops telling the parent."
  - "internal/dobbyengine/runnotice.go (`apiErrorNoticeDue` and the `ReviveAPIError` field of `RunNoticeDeps`) and internal/tenderengine/doc.go: settle whether the comments and docs describe what a revive now does and which sessions it lists as stopped."
---

Round 1 has gating findings, so the focus points at the places the fixes are expected to touch.
