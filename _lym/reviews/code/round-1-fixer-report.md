---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: The summary now says the earlier pair's cause is not established, the finding's own fallback, since no record naming which of those runs held a fixer change was available to read.
---

## Changes

- F1 (`edb7bdbc2`, with F2): `freeLeaderLock` in `internal/landingshed/finalize_batch.go` frees the lock a leading run holds without landing.
  When the attempt record holds a fixer change it first calls `keepOutOfBatches`, which restores the `failed` outcome `leadsBatch` cleared.
  It replaces the bare `freeLock` at the first `mergeNeedsSession` branch in `finalize.go` and at the conflicted-leader branch in `leadBatch`.
  The `leadsBatch` doc comment says the outcome is restored.
  The reviewer proposed inline calls at both sites; one helper avoids a second copy and keeps `finalize.go` at its ratchet length.
- F2 (`edb7bdbc2`): the `Finalize` doc line now says a fixer-change run joins no batch and leads one only once this pass's pre-verify passed at its task head, as two sentences so the comment linter accepts the line breaks.
- F3 (`a5814ae67`): the `PATTERN-landing.md` Leader line reads as the review proposed.
- F4: `_lym/landing/summary.md` says the earlier same-day pair's cause is not established; `lym loom validate-description` reports ok.
  It is not committed, as the `_lym` records are the loop's.
- Self-check follow-up (`808a2f7dc`): the retry loop's `mergeNeedsSession` branch in `finalize.go` also frees the lock through `freeLeaderLock`, and `doc.go` names the restored outcome.
  The `finalize.go` ratchet entry in `cmd/lym/filelength_test.go` is lowered to 1716, the file's new count.

No test was added or changed: F1 is a window of wasted gate work, not a wrong landing, and the review raised no coverage gap.
`lym gate test ./internal/landingshed ./cmd/lym` passes (1547 passed, 0 failed, 21 skipped) and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM: the retry loop's `needsSession` branch still freed the lock bare. Fixed as proposed (`808a2f7dc`).
- fix-consistency, LOW: `doc.go` lacked the restore. Fixed as proposed (`808a2f7dc`).
- fix-proposal: no findings.
- fix-affected-set, LOW: the same retry-loop branch. Merged with the consistency finding and fixed.
- fix-affected-set, LOW: `leadBatch` error exits end the pass through `fail` with the lock freed and the outcome still cleared. Deferred, see below.

## Disputed

None.

## Deferred

- Self-check finding (fix-affected-set, LOW): an operational error inside `leadBatch` leaves the entry outcome-less with a fixer change until the run's next pass.
  Closing it needs the outcome restored on every `fail` exit of the batch path, a restructure of the lock release beyond this round's sites.
  It lands nothing wrongly: another leader may take the entry into a chain, and the landing's own judge step leaves it out.
  The parent decides whether a board note for a restore on error exits is worth it.

## Rulings

None.
