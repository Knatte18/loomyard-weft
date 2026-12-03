---
round: 1
ledger:
  - key: relay-supervisor-import-cycle
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: lymtemp-no-run-dir-creator
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: in-area-slack-readers-unconverted
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: slackengine-reads-config-layers
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: area-root-cwd-refusal-inside-area
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: relay-hub-reads-guarded-at-four-sites
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: creel-spawn-refusal-reachable
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: claude-usage-hub-walk-under-area-hubs
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: run-area-capped-drops-killed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: creel-hubs-raw-dial
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: overview-names-leaf-importers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: scope-cpu-weight-unexported
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card17-cross-hub-creel-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-backgrounds-stale-after-attach
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: relay-rootcheck-exemption-unreachable
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: card1-repins-openroot-checks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised sixteen findings, F1 to F16 in the order above.
The gating cluster is the Slack relay and its in-area readers (F1, F3, F6), the temp-root and config-layer seams (F2, F4), and the cwd refusal that also fires inside an area (F5).
The remainder are local corrections to claims about the code or to PATTERN backgrounds.
