---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (commits `754830d92`, `895290737`): `TestRecordSeedStuck_ResumeRunsDiscussion` gained a `wantResumeMessage` field per row and compares it with the resume envelope's `message`.
  Its doc comment now says the re-seeded row's resume is a no-op success over the run the start put to work.
  The fact the fix left unverified holds: `decodeEnvelope` parsed the combined output of both rows' resume as one envelope on the passing run.
- **F2** (commit `4450fca93`): `readRunStatus` is back in `jacquardrecord_integration_test.go`.
  `_lym/landing/summary.md` no longer lists the status-read helper as moved; that edit is not committed by this round.
- **F3** (commit `4450fca93`): header line 4 of `smoke_helpers_test.go` now says the file holds no test function and names no tier.
- **F4** (commit `bc19c338a`): `waitForCurrentProducer`'s fatal message ends at the last-seen row, and its doc says the startup window is 2 unless a test raises it.

Gate repair (commit `895290737`): a comment line F1 added to that doc comment wrapped mid-sentence.
The two lines are rewritten as one sentence each; no code changed.
The self-check forks ran before this repair and did not see it.

Test runs, all passing: `TestRecordSeedStuck_ResumeRunsDiscussion` at tier 2 after F1, after F4 and after the gate repair,
and `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` at tier 1 after F2 and F3.

## Self-check

No fork returned a finding, and every fork returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
