---
round: 1
ledger:
  - key: closed-scope-brief-omits-bug-entry-exception
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: range-missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: partial-deferral-disposition-unnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: red-check-step-assumes-git
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings, none gating.

- `closed-scope-brief-omits-bug-entry-exception` (F1): the closed-scope escalation brief sends a `No test seam` or `No bug fixed` record request to a board note, though `lym loom decision add` still takes it.
  The parent chooses between accepting the gap with a narrowed summary claim and a Go change.
- `range-missing-root-cause-trailer` (F2): the bug fix's range carries no `Root-Cause:` trailer.
- `partial-deferral-disposition-unnamed` (F3): the fix step names no disposition for a finding whose messaging part alone was dropped.
- `red-check-step-assumes-git` (F4): red-check step 3 orders `git diff` where the overlay fix scope forbids git.
