---
round: 1
ledger:
    - key: stage-tmpdir-not-run-or-session-dir
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: restore-tent-reads-lym-credentials
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: events-file-writable-by-restore
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: nuget-node-count-claim-unmeasured
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: udp-unfenced-uncounted-unstated
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: agent-home-row-not-agent-view
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: tenter-network-doc-download-unmeasured-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: sent-omits-refused-heads
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: reproducing-section-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-host-not-named
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: cancel-orphans-restore
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: confinement-failure-wrong-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refusals-misreport-cause
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: budget-event-host-doc-new-hosts
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised 14 findings, all open.

The gating ones sit in the restore's confinement and measurement: the child's TMPDIR, read access to lym's credentials, a writable events file, UDP left unstated, and an unmeasured node-count claim in the report.
The rest concern the report's and docs' accuracy, refusal texts, orphan handling on cancel and one doc line.
