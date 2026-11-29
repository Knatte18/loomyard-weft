---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed sentence says a `recover-batch` digest lists every earlier attempt's renames; a waiting digest does not, since `PersistRecoveryTerminal` returns through `recordWaiting` before the merge. The sentence says `terminal recover-batch digest` instead; the rest is as proposed."
  - id: F3
    disposition: fixed-differently
    reason: "The waiting recovery and its resume are two steps of the existing walk, and the resume is the walk's done recovery, which reports a rename of its own instead of none. Its expected list is the earlier attempts' renames and its own, without the waiting one."
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (commit `993862fa7`): `failBatchInput` gained `Renames`, which `failBatch` sets on the failed digest.
  The two amendment-failure branches pass it: `PersistRecoveryTerminal` with `digest.Renames`, `RecordBatch` with `report.Renames`.
  `TestRecoverBatch_DigestKeepsEarlierAttemptsRenames` gained a recovery failed on an amended card.
  The amendment is seeded on the record's `AmendedCards` mid-recovery, as `TestRecoverBatch_AmendedCards` does it, which settles the finding's unverified fact.
  The record-batch amendment row of `TestRecordBatch_AuditOutcomes` now also asserts the digest's renames, since no test covered that call site.
  The `doc.go` digest-persistence section, the `PersistRecoveryTerminal` comment and the change description state the new rule.
- **F3** (commit `993862fa7`): the same walk gained a `NEEDS_PARENT` recovery with one rename and the done resume.
  The answer is set through `RecoverDeps.Answer`, as `TestRecoverBatch_WaitingResume` does it, which settles the finding's unverified fact.
- **F2** (commit `1b36963c6`): the Master template's `renames` description covers a recovery's earlier attempts.
- **F4** (commit `6ea595b7c`): `TestState_RoundTrip` seeds `EarlierRenames` on the recovery record.

A gate finding on two comment lines wrapped mid-sentence, in `batchfail.go` and `doc.go`, was repaired by breaking each into whole sentences (commit `81a34cd5c`).

`lym gate test` passed on `./internal/websterengine` after that repair, on `./internal/runplan` after the self-check fixes, and on `./contracts/...` after F2.
`lym loom validate-description` reported no findings.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency-1, LOW, `EarlierRenames` comment claimed every terminal digest lists the earlier renames: fixed (commit `2b36b2342`).
- fix-consistency-2, LOW, the change description's "What changes" bullet made the same claim: fixed in `_lym/landing/summary.md`.
- fix-affected-set-1, LOW, the `Digest.Renames` comment did not cover a recovery's earlier renames: fixed (commit `2b36b2342`).
- fix-affected-set-2, LOW, duplicate of fix-consistency-1 and fix-consistency-2: fixed with them.
- fix-proposal-1, MEDIUM, `auditTerminalFork` replaces a done or stuck digest with a failed one and drops its applied renames: fixed (commit `981266c24`).
  Own change in place of the proposed one: `failBatch` keeps the recorded digest's renames whenever the batch is already terminal,
  rather than threading them through `failOnCorrectness` and `failFromFindings`.
  `TestRecordBatch_ForgedTerminalRecordFails` asserts it.

## Disputed

## Deferred

## Rulings
