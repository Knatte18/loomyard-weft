---
round: 2
focus:
  - "internal/kwinplace/arm.js, activated(w) and the holder update (commit a6293205a): can a new Konsole window that KWin activates before it emits windowAdded still become the focus holder, and does a window the operator focuses after the script loads still become the holder? Check that every KWin scripting call the change adds, such as workspace.windowList(), exists in KWin 6's JavaScript API."
  - "internal/reedengine/attach_integration_test.go, TestAttach_RealTmux (commit eb350330b): does the test pin Engine.ClientPIDs against a real tmux client, an empty list with no client and after the session ends, and the attached client's pid while it is attached, and does the pid it expects match what tmux's #{client_pid} reports for a client started through startInPTY?"
  - "cmd/lym/daemonwakeups_test.go unboundedWaitFiles and pattern/PATTERN-daemon-wakeups.md (commit 916eb4053): is every reference to the deleted internal/kwinplace/parentwait.go gone, with no other declared wait removed by mistake?"
  - "internal/kwinplace/flow_test.go, TestFlow_PlaceCountsFromTheParentOrchWindow (commit 596612dd9): do the rows the change keeps still cover the left-where-it-opened path and the client-listing failure that only orchAnchor handles?"
---

Each entry names a site a fix commit changed after round 1, for round 2 to review fresh.
