---
round: 1
ledger:
    - key: farmserve-aside-dir-name-outside-lymdirs
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: older-release-finishing-later-downgrades-farm
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: stale-repin-mark-repins-farm-without-operator
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: second-holder-of-pending-release-refused-and-not-blocked
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: start-script-refuses-release-it-did-not-probe
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: repin-rejudges-only-repinning-connection
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: failed-swap-destroys-earlier-release-fallback
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: dev-build-not-named-to-farm-without-releases
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: broad-test-skips-gap-after-repin
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: pattern-background-names-test-without-release
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lymdirs-comments-miss-farm-uses
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: provisionstate-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first review, so no earlier ledger exists. All twelve findings are open.

The gating ones are the BLOCKING aside-directory naming finding (F1) and the five design-class MEDIUMs (F2 to F6). F2 is the serial downgrade race. F3 is the stale repin mark. F4 is the second holder of a pending release. F5 is the start script refusing an unprobed release. F6 is the repin that re-judges only its own connection. The rest are LOW or NIT.
