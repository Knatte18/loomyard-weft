---
round: 1
ledger:
  - key: config-area-exemption-host-git
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: relay-test-cannot-tell-inside-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: beam-start-call-timeout
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: slug-with-all-misleading-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: concurrent-starts-cross-envelopes
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unused-area-file-warning-repeats
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: boot-without-area-file-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wakeups-background-misses-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: read-cap-keeps-wrong-end
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, F1 to F9, in the order of the ledger above.
F1 is the one gate: the `lym config area` exemption lets host-side git run in the agent-written Bolt checkout, and its fix is a choice for the parent.
F2 is the one MEDIUM design finding: the relay test passes on a host fallthrough.
The rest are local corrections whose text fixes the result.
