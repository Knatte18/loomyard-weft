---
round: 1
ledger:
  - key: read-probe-misses-unlistable-or-symlinked-credential-files
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: credential-dir-placement-breaks-lym-files-pattern
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: area-git-credential-helper-reads-token-in-tent
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: tented-refusal-names-missing-network-doc
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: revival-criterion-not-driven-through-revivalwrap
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: relative-credential-paths-reach-probe
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: symlinked-old-place-tokens-not-moved-or-probed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: migration-rename-fails-across-filesystems
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-says-token-cache-logs-failed-move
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
---

Round 1 raised ten findings: two BLOCKING, three MEDIUM and five LOW.

The blocking pair concerns whether the credential read probe sees every token file, and where the credential directory sits.
The placement finding sets `PATTERN-lym-files` against the answer key's D4; the pattern entry wins.

Two MEDIUM findings wait on a choice by the run's parent: the missing `docs/tenter-network.md` and the revival test seam.
Their `fix` is marked `design-wrong` because the finding text leaves the result open.
