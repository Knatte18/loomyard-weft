---
round: 1
entries:
  - key: launch-moves-lym-state-without-lym-state-home
    status: closed
    finding: F1
    reason: "196e2124e: accountLaunch sets stateHome only when filepath.IsAbs(c.lymStateHome), which both constructors fill from LYM_STATE_HOME; a new test row covers an area without it"
---
