---
round: 2
ledger:
  - key: parent-wait-ignores-arm-budget
    rounds: [1]
    status: resolved
  - key: give-up-path-uses-prewait-snapshot
    rounds: [1]
    status: resolved
  - key: loaded-arm-script-missing-window-not-logged
    rounds: [1]
    status: resolved
---

Round 1 raised three MEDIUM findings.
Round 2 reports all three resolved and raises nothing new.
`parent-wait-ignores-arm-budget` is resolved by clamping the wait to the arm budget and wrapping its errors.
`give-up-path-uses-prewait-snapshot` is resolved by querying KWin again on the give-up path.
`loaded-arm-script-missing-window-not-logged` is resolved by the `ErrScriptMissedWindow` sentinel and the warning in `Flow.disarm`.
