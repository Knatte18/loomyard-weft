---
round: 1
focus:
  - "internal/loomshed/verifygate.go logTail: settle whether the line-boundary cut is correct at the edges (cut landing exactly after a newline, no newline after the cut, log shorter than verifyLogTailBytes, cut index 0), and whether it can index out of range."
  - "internal/loomshed/verifygate.go failureLines and verifyFailureFindings: settle whether failure lines (budget findings, failed-runs line) are quoted ahead of the tail without duplicating the lead or the closing line, and whether the BudgetOnly guard matches what the lead names."
  - "internal/shedengine/run.go budgetHaltReason, routedInStuck and the Stuck default branch: settle whether keeping line breaks in HistoryEntry.Reason (TrimSpace instead of oneLine) is applied everywhere the reason is read, including status-file readers, existing consumers of Reason and one-line output paths, and old status files."
  - "Whether HaltReport set at a bounce budget halt reaches the loom-halt note writer and keeps its newlines end to end (Result.HaltReport, status, note rendering), and whether the root cause of the flattened note (the issue's halt note) is fixed on that path rather than only in the shed engine."
  - "Tests in internal/loomshed/verifygate_test.go and internal/shedengine/run_routing_test.go: settle whether they check the line-boundary cut, the failure-lines ordering and the multi-line budget report, or only the changed strings; and whether the changed tests were run."
  - "Scope against the answer key (issue #505): the changed doc comments in shed.go, status.go, doc.go and run.go must agree with the code; settle whether any caller or doc still describes Reason or HaltReport as one-line or producer-only."
---

Seed focus for round 1, from the committed diff against the imported issue (the record has no Scope or Decisions sections).
