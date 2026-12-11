---
round: 1
ledger:
    - key: opened-session-owner-dir-missing-swept
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: sweep-doc-says-never-touches-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-and-blast-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: dry-run-lists-fewer-than-apply
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: owner-file-collision-adopted-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: orphaned-owner-files-never-swept
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: other-sweep-descriptions-name-run-dirs-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised seven findings, all open. F1 is the gating one: an opened Codex session's directory is created only after the owner is recorded, so a sweep can remove a live session's TMPDIR. F4 to F6 are LOW design findings in the sweep and owner file. F2, F3 and F7 are documentation and summary consistency fixes.
