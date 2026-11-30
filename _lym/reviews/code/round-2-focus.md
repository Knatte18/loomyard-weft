---
round: 2
focus:
  - "internal/loomcli/checklist.go, the running-row fallback in checklistWaitLine and its source constant checklistNoWaitSource: does every claim the line makes follow from what the wait hook (reviewWaitingFor, with shuttle's wait markers in internal/shuttleengine/waitmark.go) can observe, including while the row's agent is mid-turn? Check the same claim in the checklist help text, the checklistWaitLine doc comment, the TestRenderChecklist expectations and _lym/landing/summary.md, including any statement there about which waits the hook covers."
  - "internal/loomcli/checklist.go, checklistPoll: a Finalize run's pane showed `waiting on nothing` while `lym loom status` showed `Finalize: verify running 30s`. Does the range establish why the pane's hook gave no note, and does its change cover that cause? Compare how the pane and the status verb resolve the location, the status file and the verify marker path, and check that the `Root-Cause:` trailers in the range name the defect the diff removes."
  - "internal/loomcli/checklist.go, checklistWaitLine: does every branch yield exactly one line for any input, including a wrapped multi-line yaml decode error from verifytree.ReadMarker, and is that covered by a test?"
  - "internal/loomcli/checklist.go, the checklist command's Long help text: does it agree with every wait-line form checklistWaitLine can produce (full reason, running row, unreadable wait, paused or blocked or failed run waiting on a resume)?"
---

The entries cover the sites where the wait line's wording and its cause are open questions.
