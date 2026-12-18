---
round: 1
ledger:
  - key: codex-writable-roots-per-hub-cache
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: acceptance-criteria-tier-and-economy
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: path-rewrite-misses-pane-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d10-refusal-site-refusedstart
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d5-drops-npm-config-cache
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: create-go-caches-ahead-source
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: planting-bound-tool-configs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: budgets-vs-cold-restore
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: multi-machine-rollout
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: deferred-nuget-rustup-facts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tenter-side-work-and-split
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: nuget-trial-note-conflict
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farm-first-run-variables
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d4-which-settings-created
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d10-bound-ways-past-required
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: npm-builtin-config-unprobed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: scope-in-names-tenter-fixture
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fnm-link-fact-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-check-policy-sets-required
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d2-write-claim-d12-tmpdir
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: q13-missing-from-open-risks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round; there was no earlier ledger. The 21 findings F1 to F21 map one to one onto the keys above in review order. Two are BLOCKING design findings: the Codex writable roots mechanism and the acceptance criteria that break the tier and test-economy rules. Eight are MEDIUM design findings about the record meeting existing code (pane-line `PATH`, `refusedStart`, `npm_config_cache`, `createGoCachesAhead`), unstated bounds and deferred facts. Two are decision-class and go to the parent. The rest are LOW and do not gate.
