---
round: 1
ledger:
    - key: subtest-skips-inside-trun-on-windows
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: root-venv-without-ruff-blocks-path-fallback
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: format-notes-comments-still-one-per-language
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised three findings.
F1 (BLOCKING) is a Windows-bound subtest that skips inside `t.Run` instead of being left ungenerated.
F2 (MEDIUM, design) is a worktree root `.venv` without ruff that turns off the PATH fallback for a nested project.
F3 (LOW) is two stale comments in `format.go`.
Each review fix names its exact result, so all three are mechanical.
