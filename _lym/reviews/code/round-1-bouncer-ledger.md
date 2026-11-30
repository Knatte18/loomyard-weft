---
round: 1
ledger:
  - key: config-key-memory-mb-named-bare
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: carried-cap-oom-kill-unreported
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: scope-start-refusal-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: scope-start-refusal-with-no-carried-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: carried-cap-always-forbids-swap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: low-cpu-weight-on-run-memory-capped
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: gateslot-docs-call-tier-uncapped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, and every key is new.
The findings centre on what follows from giving a shell with no cap of its own a separate scope that carries the session's cap:
how a kill at that cap is reported, what happens when the scope does not start, which limits are carried,
and which callers get the low CPU weight.
The rest are a test gap on the new refusal and wording in the package docs.
