---
round: 1
ledger:
  - key: pattern-loom-core-declared-text-not-landed
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: beam-mark-test-prewrites-account-free-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: four-pattern-entries-rewritten-without-decision
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: records-family-drops-real-git-steps
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pusher-test-serial-without-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-explain-through-other-symbols
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: recipe-row-misnames-table-rows
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: seven findings. F1 (declared PATTERN text not landed, headroom conflict) and F3 (four other entries rewritten for room) both wait on the parent's ruling on room. F2 is a test that pre-writes the state it should check. F4 asks to restore two dropped real-git steps. F5, F6 and F7 are small local corrections.
