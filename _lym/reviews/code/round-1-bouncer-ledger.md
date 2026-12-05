---
round: 1
ledger:
  - key: parent-wait-ignores-arm-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: give-up-path-uses-prewait-snapshot
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: loaded-arm-script-missing-window-not-logged
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
---

Round 1 raised three MEDIUM findings and no BLOCKING one.
F1 and F2 concern `awaitParentBeforeLaunch` in `internal/kwinplace/arm.go`: the wait is not clamped to the arm verb's remaining budget and its errors are unwrapped, and the give-up path plans from the pre-wait snapshot instead of querying KWin again.
Both fixes are fully specified by their finding text.
F3 concerns `Runner.Disarm` in `internal/kwinplace/runner.go`: a script that is still loaded when the window shows is not logged.
Its fix adds a new signal between `Runner` and `Flow.disarm` with a race the finding itself flags as unverified, so it needs a fresh review.
