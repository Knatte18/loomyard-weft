---
round: 1
focus:
  - "internal/farmserve/treestore.go (joinLease, leaveLease, discardBroken): trace a store marked broken while new leases keep joining and later checkouts run in it. Can the broken repository be reused, relisted as held or never removed, and does a later failure or success leave `broken` and the list in a state that matches the doc comments?"
  - "internal/farmserve/connection.go (answerLease, endRun, cancelRun, endLease, connection teardown) and every other path that removes or sweeps a tree store: is each joinLease matched by exactly one leaveLease, and can anything still remove the store while a granted lease relies on it?"
  - "internal/gatecli/farmattempt.go, the extraGroups loop: when the dependency deadline expires while another language's archive is gathered, does the attempt behave as the new doc comment and internal/gatecli/farmdoc.go say, and does a test reach that path?"
  - "internal/farmlisten/dependencies.go (DependencySource.run, fetchFile) and the farmTree implementation: does the new deadline actually end every blocking step of the gathering, including a toolchain program whose own children hold its pipes? Compare with the decision record's fix text, which also names a client with a timeout."
  - "internal/farmlisten/relay.go and internal/farmwire/mux.go: with separate output and results bounds, check that ResultsBufferBytes holds a worst-case results file as framed, what the per-run memory bound now is, and whether any doc or comment elsewhere still describes a single buffer bound."
  - "internal/farmserve/runsession.go (resultsFileChunks): can anything of the run still change the path between the Lstat and the open, and are there other reads of run-owned files after the runner ends that would block or follow a link the same way?"
---

Seed focus for round 1, set from the decision record and the committed diff `6eadb4a3..HEAD`. No verdict is implied by any entry.
