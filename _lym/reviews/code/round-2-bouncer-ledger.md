---
round: 2
ledger:
    - key: tier0-move-and-rig-sharing-not-made
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: gated-tier1-cut-claim-unpaired-runs
      rounds:
        - 1
      status: resolved
    - key: bound-not-raised-claim-understates-concurrency
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: light-weighted-tests-compile-farm-server
      rounds:
        - 1
      status: resolved
    - key: comments-say-one-unit-hold-takes-two
      rounds:
        - 1
      status: resolved
    - key: startgate-ignores-light-weight-for-stand-ins
      rounds:
        - 1
      status: resolved
    - key: ordered-unit-handout-untested
      rounds:
        - 1
      status: resolved
    - key: study-outcome-names-task-slug
      rounds:
        - 1
      status: resolved
    - key: farm-file-header-split-mismatch
      rounds:
        - 1
      status: resolved
    - key: after-measurement-not-on-head
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: NIT
      fix: mechanical
---
Round 1 opened every key; its blocker was that no decision had moved from a live rig into tier0 rows.

Round 2 saw six caller-side rows moved to tier0 with assertions no looser, and most other keys closed.
The study-outcome finding was withdrawn: the research index asks an outcome item to name its landing commit or slug.

The blocker remains in narrower form.
The crash, shortage and budget re-run fallback rows still run on the live lease farm,
and the live-hub flows of local gate calls have not been examined.
The change description still understates how far some tests' unit share fell,
and the final code has no paired before-and-after measurement, which needs a base build the fixer cannot make.
