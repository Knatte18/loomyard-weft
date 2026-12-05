---
round: 1
ledger:
    - key: section5-missing-loaded-files
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: brief-overstates-design-works
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d10-differences-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: session-binary-single-run-vs-cap
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: load-bearing-claims-no-evidence
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: trial-writes-real-plugins-dir-updater-on
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: login-cleanup-gaps
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: killed-run-prints-like-measurement
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: proc-environ-statement-wrong
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised nine findings and no earlier ledger exists.
The gating ones are the BLOCKING section 5 gap and the MEDIUM trial-program warning about the shared plugin directory and updater.
The rest are wording, evidence and cleanup corrections, and one decision on the Cap's run count deferred to the parent.
