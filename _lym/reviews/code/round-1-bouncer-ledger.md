---
round: 1
ledger:
    - key: zero-friction-timeout-restart-loop
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: spec-test-dropped-assertions
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: failreflection-order-config-and-backoff
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: undecodable-reflection-record-halts-step
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: agentshuttle-doc-stale-users
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: nearestorch-doc-names-tidy-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lymdirs-doc-missing-constant-names
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised seven findings. F1 (BLOCKING design) is a timeout_min of 0 that makes the starter start and kill an agent forever. F2 is the spec test rewrite that dropped three assertions. F3 and F4 are LOW design findings on failReflection ordering and on an undecodable record. F5 to F7 are doc wording findings. All seven are open and none has recurred.
