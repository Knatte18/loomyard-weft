---
round: 1
ledger:
  - key: restored-lymfarm-restarted-with-farm-word
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dev-farm-server-not-static
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: bare-farm-forms-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: summary-claims-start-moves-migrated-lym
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-omits-bare-farm-modes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-plural-binaries-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: stale-farmlisten-test-name
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened seven keys, all from the move of the farm server from the separate lymfarm program into lym.

The one gating key is the rollback on a farm's first update from lymfarm: the restored old binary would be restarted in the `farm serve` form it does not know.
The review's proposed correction is to restart in the bare `serve` form.
It flags as unverified whether a test asserts that the restarted server's argv opens with `farm`.

The dev-build key needs a choice by the run's parent: build the dev lym statically too outside macOS, or accept the gap and record it as a ruling.

The bare `serve` and `--probe` forms have no test, and the rest are wording corrections in the change description, a package doc, comments, messages and one test name.
