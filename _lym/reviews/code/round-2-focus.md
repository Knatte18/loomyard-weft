---
round: 2
focus:
  - "internal/landingshed/finalize_gather.go, gatherBatch: under a clock that moves between calls, does a landing_batch wait get recorded only when the gather slept, on every return path (no run due, own entry gone, full batch, pause, error)? Does a test in finalize_gather_test.go fail if a wait that never slept is recorded?"
  - "internal/reportengine, selectPairRuns in timing.go and TestComputeTiming in timing_test.go: would a test fail if the landing wait record were no longer read at a finished or in-flight run's pair branch tip, and would one fail if an undecodable record stopped raising its finding?"
  - "internal/landingshed tests: is it pinned that a running candidate with an empty LastReviewRow is waited for, and that the parent-lock guard reports its last stretch when the lock wait ends without the lock?"
  - "Commit messages of the review range: is every limit widened in a test that exists at the review base named by a Loosened-Check trailer with a measured cause, including the import allowlist test TestToldGeometryInvariant_AllowlistOnly in both internal/landingshed and internal/reportengine?"
  - "Descriptions of landing.batch_wait_min, including the BatchWaitMin field doc in internal/landingshed/config.go: does each agree with the code that only a run past its recipe's last review row is waited for?"
---
