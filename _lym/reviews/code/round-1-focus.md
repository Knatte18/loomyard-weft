---
round: 1
focus:
  - "Trace every path that writes or replaces a BatchState or its Digest after an attempt recorded renames (record-batch in internal/websterengine/recordbatch.go, including on a recovery-kind record; begin-batch's new record; reset; failBatch; recordWaiting). Does each keep EarlierRenames and the recorded renames wherever the persisted digest should still list them?"
  - "In recordedRenames (internal/websterengine/recoverbatch.go), check for each prior digest status (done, stuck, dead, failed, waiting) which renames the post-batch pass had applied to later cards, and whether the carried list matches that. Include the failed paths that run after PostBatchChecks, and a waiting attempt resumed by a later recovery."
  - "Check mergeRenames against sequences of renames across attempts: a later attempt renaming an earlier attempt's new glyph, a rename that is reverted, and an old glyph repeated within one list. Is the resulting list correct for every reader of the persisted digest, as the code comments and the Master template describe it?"
  - "Check that TestRecoverBatch_DigestKeepsEarlierAttemptsRenames and its neighbours cover the behaviours the diff adds, such as a waiting prior and a failure between two recoveries."
  - "Check the claims in the changed Master stencil, the doc comments and _lym/landing/summary.md against the code, including the Merge danger door and blast radius given the new run-state field and who else reads or writes that record."
---

The diff adds a field to the run record and merges it into the terminal digest in the recovery path.
The answer key is a decision record alone, with the board entry under its `## Goal`.
