---
round: 1
ledger:
  - key: push-rules-under-repository-options-omit-git-c
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: repository-option-reason-covers-git-dir-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: bare-cd-plus-repository-option-advice-incomplete
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all open.

- `push-rules-under-repository-options-omit-git-c` (F1, gating): a push, or a push after a `git remote` change, under `--git-dir` or `--work-tree` is counted under a push rule whose text names neither the option nor `git -C`.
- `repository-option-reason-covers-git-dir-only` (F2): the stated reason for counting both options holds for `--git-dir` alone, in both burler stencils, the `mutatingGitCommands` doc comment and `doc.go`.
- `bare-cd-plus-repository-option-advice-incomplete` (F3): after a bare `cd`, the option wording advises `git -C <dir>` without saying the path must be anchored.

The review rejected two lens findings only as duplicates merged into F1.
