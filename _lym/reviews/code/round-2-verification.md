---
round: 2
entries:
  - key: upkeep-test-fakes-backstop-seams
    status: closed
    finding: F5
    reason: "Commit e6cf7dcdc replaces the seam-faking test in internal/landingshed/finalize_queue_test.go with TestQueueUpkeepOrder_BackstopsBeforeItPrunes asserting slices.Equal(queueUpkeepOrder(), []queueUpkeep{upkeepBackstop, upkeepPrune}), drops the store, mark and BackstopSeams setup, keeps the slices and landingqueue imports, updates the header line, and _lym/landing/summary.md lines 39 and 58-61 name the new test as pinning the order."
  - key: finalize-ratchet-not-lowered
    status: closed
    finding: F6
    reason: "Commit 3e0090656 lowers the internal/landingshed/finalize.go entry at cmd/lym/filelength_test.go:43 from 1711 to 1705, which equals wc -l internal/landingshed/finalize.go (1705), with column alignment kept."
---
