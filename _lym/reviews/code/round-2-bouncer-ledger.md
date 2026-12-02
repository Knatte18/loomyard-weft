---
round: 2
ledger:
    - key: codex-manifest-marks-undelivered-claude-md-native
      rounds:
        - 1
      status: resolved
    - key: engine-parity-claude-md-on-codex-unrecorded
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: blast-radius-understates-codex-sessions
      rounds:
        - 1
      status: resolved
---
Round 1's manifest finding is resolved: the Codex manifest now lists the shadowed `CLAUDE.md` as omitted with a reason.
The blast-radius word is corrected to `codex`, so that finding is resolved too.
The engine-parity finding stays open as round 2's F1: the parent ruled the exception in scope, and the background file `pattern/PATTERN-engine-parity.md` still needs a bullet under `## The launch manifest` stating it.
