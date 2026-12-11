---
round: 1
ledger:
  - key: exit-note-lost-on-late-resume-refusal
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-misstates-beam-slug-read
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised two MEDIUM findings and no gating one.

- `exit-note-lost-on-late-resume-refusal` (F1): a resume after an exit that the session refuses only at its first turn end restarts fresh without the exit note.
  The parent chooses between accepting the gap and carrying the note, which may need new watcher or engine state.
- `summary-misstates-beam-slug-read` (F2): the change summary says the beam slug is read once at watcher start, but it is read at each relaunch after an exit.
  Only the description is wrong.
