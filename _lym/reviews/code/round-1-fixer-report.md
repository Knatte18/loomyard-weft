---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording, that a clear happens only when the hold came to stand after Clear ran, is false. A hold that comes to stand between the pre-check and Clear is also refused after Clear, and so is a bolt-hold entry that SyncBoltHold writes after the pre-check under a hold that already stood."
---

## Changes

- F1, commit `9ae686301`, fixed differently: the doc comment of `Resume` in `internal/tenderengine/resume.go` now says a refused bolt-hold slug has nothing lifted,
  and that the refusal clears nothing unless the hold or that entry appeared after the resume first read them.
  The proposed text, "and with nothing cleared unless the hold came to stand only after Clear ran", was not used.
  `Resume` reads the hold and the record at `readResumeHold` before `req.Clear`,
  so the window opens at that first reading and not when `Clear` runs.
  `SyncBoltHold` in `internal/tenderengine/bolthold.go` can also add the bolt-hold entry inside that window while the hold already stands.
- No code or test changed, so no test needed a red check.
- `lym gate test ./internal/tenderengine` passed and `lym loom lint-comments` reported no finding.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
