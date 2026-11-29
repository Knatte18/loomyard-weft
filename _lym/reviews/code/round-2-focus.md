---
round: 2
focus:
  - "In internal/websterengine, follow every path that persists a digest once runplan.PostBatchChecks has applied a batch's renames to later cards, including failBatch (batchfail.go) as reached from PersistRecoveryTerminal (recoverbatch.go) and RecordBatch (recordbatch.go): does that digest, and each later recovery's persisted digest as merged by recordedRenames, list exactly the renames that were applied, and none that were not?"
  - "Do the statements about which renames a digest lists agree with the code and with each other: both the recovery wording and the `renames` field description in contracts/stencils/webster/webster-template-master.md, and the claims in _lym/landing/summary.md, for done, stuck, waiting and failed digests?"
  - "Would a test fail if recordedRenames (recoverbatch.go) stopped excluding a waiting digest's renames, or if the EarlierRenames field were lost between SaveState and LoadState?"
---
