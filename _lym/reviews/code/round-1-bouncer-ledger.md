---
round: 1
ledger:
    - key: codex-manifest-marks-undelivered-claude-md-native
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: engine-parity-claude-md-on-codex-unrecorded
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: blast-radius-understates-codex-sessions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised three findings.
F1 asks the Codex manifest to omit the CLAUDE.md that a heddle-rendered override shadows.
F2 is the parent's ruling on `PATTERN-engine-parity`: accept the exception and land a PATTERN sentence, or withdraw the entry.
F3 corrects the blast-radius word in the change description.
