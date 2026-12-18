---
round: 3
ledger:
  - key: codex-writable-roots-per-hub-cache
    rounds: [1]
    status: resolved
  - key: acceptance-criteria-tier-and-economy
    rounds: [1, 2]
    status: resolved
  - key: path-rewrite-misses-pane-line
    rounds: [1, 2]
    status: resolved
  - key: d10-refusal-site-refusedstart
    rounds: [1, 2]
    status: resolved
  - key: d5-drops-npm-config-cache
    rounds: [1, 2]
    status: resolved
  - key: create-go-caches-ahead-source
    rounds: [1]
    status: resolved
  - key: planting-bound-tool-configs
    rounds: [1, 2]
    status: resolved
  - key: budgets-vs-cold-restore
    rounds: [1]
    status: resolved
  - key: multi-machine-rollout
    rounds: [1, 2]
    status: resolved
  - key: deferred-nuget-rustup-facts
    rounds: [1, 2]
    status: resolved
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
    status: resolved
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

Round 1 raised 21 findings, one per key above; two were BLOCKING.
Round 2 raised 8, none BLOCKING and none on a new key, each carrying an open round-1 key.
Round 3 raised none and reports all eight round-2 findings resolved, so every key is now resolved.

Round 3 also listed items below `BLOCKING` under `## Rejected` without raising them as findings, so they have no ledger key:

- the `tenter: ` versus `lym tenter: ` prefix in D10;
- the Go cache settings missing on a `none` scoper hub;
- no criterion for tent-setting precedence over session settings or tier env entries;
- the D6 npmrc refusal asked of a test that drives `Confinement.Check` alone;
- no criterion for D4's Codex writable root, and a parity test that does not compare settings;
- D2 citing `startTempDir`, which another branch removes;
- an Open-risks line that calls tenter's `nested-start-private-tmp-dir` still running.
