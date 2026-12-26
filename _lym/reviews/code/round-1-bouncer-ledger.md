---
round: 1
ledger:
  - key: dossier-becomes-task-by-label-swap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dossier-slug-can-be-started
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: red-first-gate-holds-dossier-run-on-bug
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stop-steps-name-one-output-file
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: land-notice-comments-omit-dossier-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: doc-says-closing-dossier-done-ends-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-refusal-halt-single-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: bench-pair-docstrings-omit-groundwork
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found nothing BLOCKING.
The one gating item is the guard that should keep a dossier a note: it reads only the incoming labels.
The other design items are two edge cases, starting a dossier's slug and the red-first gate on a dossier run of a bug entry.
The rest is wording the change left stale, plus one halt message that fits only one of its two causes.
