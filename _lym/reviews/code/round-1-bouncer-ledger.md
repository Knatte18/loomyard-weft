---
round: 1
ledger:
  - key: change-description-codex-gap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: change-description-blast-radius
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: statusline-refresh-doc-omits-beat
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shuttleengine-doc-missing-space
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: battenshed-test-comment-hook-write
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review approved the diff and raised five consistency findings.
Two are in the change description: a Codex gap that cannot occur (F1) and a blast radius that names too little (F2).
Three are comment or doc wording: the refresh interval's doc (F3), a missing space in the package doc (F4) and a stale "hook write" test comment (F5).
Each finding states the exact text of its fix, and none asks for a change in behavior.
