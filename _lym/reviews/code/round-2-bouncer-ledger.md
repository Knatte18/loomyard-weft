---
round: 2
ledger:
    - key: config-key-memory-mb-named-bare
      rounds:
        - 1
      status: resolved
    - key: carried-cap-oom-kill-unreported
      rounds:
        - 1
      status: resolved
    - key: scope-start-refusal-untested
      rounds:
        - 1
      status: resolved
    - key: scope-start-refusal-with-no-carried-cap
      rounds:
        - 1
      status: resolved
    - key: carried-cap-always-forbids-swap
      rounds:
        - 1
      status: resolved
    - key: low-cpu-weight-on-run-memory-capped
      rounds:
        - 1
      status: resolved
    - key: gateslot-docs-call-tier-uncapped
      rounds:
        - 1
      status: resolved
    - key: pane-cap-key-name-declared-twice
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's findings centred on what follows from giving a shell with no cap of its own a separate scope that carries the session's cap,
plus a test gap and wording in the package docs.
The round 2 review reports each of them resolved.

Round 2 raises one new key: `gatecli` declares its own copy of the name of reed's pane cap key,
which `PATTERN-code-conventions` requires to be declared once.
The finding text fixes the result, so its fix is mechanical.
