---
round: 2
focus:
  - "internal/loomcli/runshub_helper_test.go: is every runs hub start state used by a newRunsFixture or newQueueHub call in internal/loomcli registered as a package-level hubforge.Registration, with no lazy or mutex-guarded construction?"
  - "internal/loomcli/finalize_queue_integration_test.go, TestFinalizeQueue_LandsABatch: does a test assert that the batch member whose commit is the chain's tip records, lands and keeps in its tracked index row its own commit?"
  - "_lym/landing/summary.md: does the description's opening claim about checked scenarios match its Behaviours no longer reached section?"
---

Targets the fixes to the round 1 findings that a fresh reviewer has not yet seen.
