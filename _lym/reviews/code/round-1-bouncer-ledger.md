---
round: 1
ledger:
    - key: child-processes-rule-omits-suspendrole
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: resume-stop-shares-restep-cap
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: status-spec-missing-resume-stop-key
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: no-test-pins-beamdown-suspend
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failed-run-stays-halted-gap
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: beamdown-resume-claims-vs-callers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: orchcli-doc-endrole-contradiction
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised seven findings (F1 to F7), mapped in order to the keys above. Gating: F1 (BLOCKING, pattern rule), F2 and F4 (design, MEDIUM). Nothing carried from earlier rounds.
