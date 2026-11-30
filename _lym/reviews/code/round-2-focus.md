---
round: 2
focus:
  - "Batch gate results across attempts: follow a batch report's red gate with unrelated failures through every path that replaces or rebuilds the batch's digest (failBatch in internal/websterengine/batchfail.go, its callers in recordbatch.go, recover-batch and PersistRecoveryTerminal in recoverbatch.go) and settle whether the run's state and summary.md still name every attempt's unrelated failures, without listing one twice."
  - "Readers of recorded batch gates: check that AppendBatchGateFailures (internal/websterengine/summary.go) and the progress rendering (render.go) agree on which batches and attempts they list, and that the summary section's lead-in is true of every bullet, stuck batches included."
  - "Run-end summary coverage: settle whether a test would fail if appendRecordedSections stopped writing the batch gate section into summary.md, with the expected text taken from a literal."
---

The entries cover the paths where recorded batch gate results are written, carried and shown.
