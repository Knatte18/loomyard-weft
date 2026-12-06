---
round: 1
ledger:
  - key: relay-caller-level-test-missing
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: dobby-tick-starts-daemon-while-terminal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings.
F1 maps to `relay-caller-level-test-missing`: the board entry asks for a caller-level test and the diff tests only the starter, so the parent rules on it.
F2 maps to `dobby-tick-starts-daemon-while-terminal`: the daemon start in `ensureThroughArea` runs before the presence check on each prime dobby tick.
Neither is gating, so the round converges.
