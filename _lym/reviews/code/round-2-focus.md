---
round: 2
focus:
  - "internal/landingshed/finalize.go (mergeNeedsSession branch of the lead path) and internal/landingshed/finalize_batch.go (leadsBatch, and the leader-conflicted branch of leadBatch): leadsBatch clears a fixer-change run's failed outcome before a batch is known to form. Settle whether every way out of leadBatch that frees the lock leaves the entry with outcome failed while its attempt record still holds a fixer change, so no other leader's takeBatchEntries takes it into a chain."
  - "internal/landingshed/doc.go rule that an entry with no outcome gets failed before its run works with the lock freed: settle whether the diff's lead path keeps that rule on each lock-freeing exit, including the bisectBatch culprit path and the alone path's fixer runs."
  - "internal/landingshed/finalize.go Finalize doc comment and pattern/PATTERN-landing.md Leader and Batch bullets: settle whether they describe a fixer-change run that leads only once this pass's pre-verify passed at its task head, and whether the Leader line names the run's outcome as failed rather than none, against the declared PATTERN-landing text."
  - "_lym/landing/summary.md opening section: settle whether it accounts for both incidents the board entry's Seen section names, or says the cause of one is different or unknown."
---

Round 1 raised one gating design finding on lock-freeing exits of the lead path, and three LOW consistency and scope findings.
