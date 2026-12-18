---
round: 2
ledger:
  - key: codex-writable-roots-per-hub-cache
    rounds: [1]
    status: resolved
  - key: acceptance-criteria-tier-and-economy
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: path-rewrite-misses-pane-line
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d10-refusal-site-refusedstart
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d5-drops-npm-config-cache
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: create-go-caches-ahead-source
    rounds: [1]
    status: resolved
  - key: planting-bound-tool-configs
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: budgets-vs-cold-restore
    rounds: [1]
    status: resolved
  - key: multi-machine-rollout
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: deferred-nuget-rustup-facts
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: tenter-side-work-and-split
    rounds: [1]
    status: resolved
  - key: nuget-trial-note-conflict
    rounds: [1]
    status: resolved
  - key: farm-first-run-variables
    rounds: [1]
    status: resolved
  - key: d4-which-settings-created
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: d10-bound-ways-past-required
    rounds: [1]
    status: resolved
  - key: npm-builtin-config-unprobed
    rounds: [1]
    status: resolved
  - key: scope-in-names-tenter-fixture
    rounds: [1]
    status: resolved
  - key: fnm-link-fact-unpinned
    rounds: [1]
    status: resolved
  - key: no-check-policy-sets-required
    rounds: [1]
    status: resolved
  - key: d2-write-claim-d12-tmpdir
    rounds: [1]
    status: resolved
  - key: q13-missing-from-open-risks
    rounds: [1]
    status: resolved
---

Round 1 raised 21 findings (F1 to F21), one per key above, in that order. Two were BLOCKING: the Codex writable roots mechanism and the acceptance criteria. Two were decision class (tenter-side work and split; the NuGet trial note), and both are settled by added entries.

Round 2 raised 8 findings, none BLOCKING, and no new key. Each carries an open round-1 key:

| Round 2 | Key |
| --- | --- |
| R2-F1 | d5-drops-npm-config-cache |
| R2-F2 | multi-machine-rollout |
| R2-F3 | planting-bound-tool-configs |
| R2-F4 | path-rewrite-misses-pane-line |
| R2-F5 | acceptance-criteria-tier-and-economy |
| R2-F6 | d4-which-settings-created |
| R2-F7 | d10-refusal-site-refusedstart |
| R2-F8 | deferred-nuget-rustup-facts |

The other thirteen keys are resolved. q13-missing-from-open-risks was reported outdated: an added entry answers the question.
