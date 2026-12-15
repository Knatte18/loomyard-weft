---
round: 1
ledger:
  - key: machine-setup-kernel-verdict-reverses-record
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-tent-git-writes-stale-landlock-leniency
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pattern-agent-addressing-raw-switch
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hubview-tenting-write-not-refused-in-na
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: hub-view-doc-omits-na
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-strand-broker-switch-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shuttleengine-doc-off-linux-error
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beamcli-doc-switch-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: creelengine-doc-switch-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: strandbroker-ruletenting-comment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: na-click-reported-as-failure
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 was the first review, so there is no earlier ledger. It raised 12 findings, none BLOCKING. The one `design` finding is F4, at LOW. The `decision` finding F1 is MEDIUM and waits for the parent. F2 and F3 are MEDIUM `consistency` findings about stale pattern text. The rest are stale docs and comments, plus one NIT. The verdict is CONVERGED.
