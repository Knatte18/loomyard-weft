---
round: 1
ledger:
  - key: followup-note-slug-cut-clash
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: followup-note-slug-rune-split
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both on `internal/darnengine/spec.go#followupNoteSlug`.

- `followup-note-slug-cut-clash` (F1): cutting the task slug to fit the board's limit can map two tasks to one note slug, or a task to its own slug. The proposed fix adds a hash tail to a cut slug, which changes the rule for the note slug, so it needs a fresh review.
- `followup-note-slug-rune-split` (F2): the byte cut can split a multibyte rune. The proposed fix steps the cut back to a rune boundary.
