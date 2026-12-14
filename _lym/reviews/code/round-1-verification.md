---
round: 1
entries:
  - key: viewcli-test-hand-writes-shed-records
    status: closed
    finding: F1
    reason: "0834b225c: internal/viewcli/hubs_test.go#seedHaltedRun seeds both status files with loomshed.Seed, drives a real shedengine.Shed (Yield at Run-Shed, Stuck at Code-Review) and records the facts with shedengine.RecordHaltFacts; no state.WriteJSON remains"
---
