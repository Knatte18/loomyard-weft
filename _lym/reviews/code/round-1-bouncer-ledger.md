---
round: 1
ledger:
  - key: rerender-step-comment-omits-uncommitted-writes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
The comment above the re-render step folded into `TestConfigOverRealHub` names the untracked rendered board files as what the step leaves behind, but not its default-layer writes, which most likely stay uncommitted under `FABRIC_SKIP_GIT`.
The fix is a comment reword; the step's ordering reason still holds.
