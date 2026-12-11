---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed arguments break the replay. checkRunLocks judges every entry against origin, so passing ProjectRecordHeld(before) in changeEntry, or false in removeEntry, refuses later changes and removals of a commit that had already applied a body correction. The waiver stays and changeEntry refuses the unchecked body change itself."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1 (`c6ab9eb43`), fixed differently.
  `changeEntry` returns `ProjectRecordLockedError` for a body change onto a record-held origin entry whose commit parent held no project record.
  `replayCorrectsBody` stays, with a new doc comment; the paragraph in `internal/boardengine/doc.go` is updated.
  Not made: deleting `replayCorrectsBody`, passing `ProjectRecordHeld(before)` in `changeEntry` and `false` in `removeEntry`.
  Evidence: `checkRunLocks` walks all of `loaded` (origin) against `after`, which holds every earlier applied change.
  With `false` in `removeEntry`, the removal of entry `b` was refused for project `a`'s corrected body.
  The review's unverified fact holds: `replayRow` sets `origin` apart from `parent` and `commit`.
  Two rows added to `TestFabricReplay`, red-checked in tier 0:
  - `BodyEditMadeBeforeTheProjectRecordIsRefusedOnceOriginHoldsIt` failed with the new refusal disabled: no refusal, body `"new"`.
  - `BodyCorrectionOfAHeldProjectRecordLandsWithALaterRemoval` failed with `replayCorrectsBody = false` (correction refused),
    and with `false` in `removeEntry` alone (removal of `b` refused).
- F2 (`233280206`): the orch role contract says the operator or an orch may correct the body's wording.
- F3 (`78c2784b3`): the `RecordWarning` comment states what each of the two warnings names.
- F4 (`9c81ce45b`): `upsertLocked`'s doc comment is back on it.
- F5 (`6b9ca202b`): the pawl recipe test comment states the lock as it is.
- Self-check fixes (`6c48e3e8a`): see below.

Verification: `lym gate test ./internal/boardengine ./internal/loomrecipe ./contracts/orchrole` passed in tier 0 (0 failed, 13 skipped).
One comment line in `replay.go` was split after that run; `go vet ./internal/boardengine` and the comment lint passed on it.

## Self-check

- fix-proposal, MEDIUM, F2 text lacked the Finalize bound: fixed, also in the same sentence of `docs/overview.md`.
- fix-proposal, LOW, F5 comment lacked the Finalize bound: fixed.
- fix-code-consistency, MEDIUM, and fix-code-correctness, LOW (merged): `ProjectRecordLockedError`'s doc and message did not fit a replay refusal: fixed.
  The message now says the edit is refused, with no mention of a session.
- fix-code-consistency, LOW, `doc.go` omitted that the refusal needs a record-held origin entry: fixed.
- fix-code-correctness, LOW, a board commit may carry several writes, so its parent is not always the state a write was judged against: fixed.
  The comment and `doc.go` now say the replay takes the parent as that state.
  The behaviour is unchanged: telling the writes of one commit apart would need the commit to record its writers.

## Disputed

None.

## Deferred

None.

## Rulings

None.
