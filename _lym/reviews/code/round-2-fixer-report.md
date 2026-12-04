---
dispositions:
  - id: F11
    disposition: fixed-differently
    reason: "The four lines became one, as proposed in effect, but not with the proposed text: \"A run kept here prints\" also covers a barred run, which the paragraph's next line says prints only under a farm request. The line keeps \"A run the machine choice keeps here\"."
  - id: F12
    disposition: fixed-differently
    reason: "The proposed deletion of \"It is also nil on a record written before the field existed.\" would drop a true fact a reader of old records needs. The two comment lines are joined into one instead, which cuts the same line and keeps both nil cases."
  - id: F13
    disposition: fixed
---

## Changes

- F11: `internal/gatecli/doc.go` replaces the four lines on what a locally kept run prints and records with one.
  The file is at 1035 lines, its ratchet entry, so the entry is unchanged.
  The grant-beats-a-move and kept-weighing rules stay on `placeTier` in `farmchoice.go`.
- F12: `internal/gateslot/runlog.go` joins the two lines on a nil `Placement`.
  The file is at 1038 lines, its ratchet entry.
- F13: `_lym/landing/summary.md` gains a Design decisions bullet on the tier-timeout unit going from 500ms to 3s, with its measured cause.
  Its Tests section replaces the sentence on the removed barred-run row with the two proposed sentences.
  Beyond the proposal, the `TestChooseMachine` sentence there now says it pins literal values and compares the whole choice,
  since the sum check it described is gone, and the stderr bullet names the line for a farm that went down during the wait.
  `lym loom validate-description` passes.

No test was added or changed, so there was nothing to red-check.

Verification:

- `lym gate test ./cmd/lym ./internal/gatecli ./internal/gateslot` ran tier0: 1685 passed, 0 failed, 81 skipped, exit 0.
- That run does not include the file-length guard, which is limited to parent-align and finalize.
  A shell comparison of each `fileLengthRatchet` entry with its file's line count found no file past its entry.
- `lym loom lint-comments` against the merge base passes.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
