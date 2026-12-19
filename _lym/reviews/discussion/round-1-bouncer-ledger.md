---
round: 1
ledger:
    - key: d6-file-length-rule-table-lost-from-task-gates
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-one-case-trim-breaks-background-cited-farm-checks
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-farmserve-rig-file-unix-only-and-mixes-tiers
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d5-keep-marker-carry-conflicts-with-d6-fold
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d7-package-ran-proof-rests-on-per-call-totals
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d2-lists-families-its-criterion-excludes
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: test-growth-guard-risk-defers-settled-count-fact
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d6-clitree-walk-fold-breaks-serial-run-and-path-citation
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: driftcli-note-question-the-run-can-settle
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first round, opened nine keys and resolved none.

The design faults fall in two groups.
The first is what the cut may lose: the file-length ratchet table (D6), the farm checks that `pattern/` backgrounds credit to cited tests (D4, D5, D8), and the serial `TestCLITree_EveryCommand` walk cited by file path (D6, D8).
The second is premises that do not hold: the farmserve rig file's build constraint and tier mix (D3), the per-package run proof (D7), and rule families listed for moving that D2's own criterion excludes (D2).

The other three keys are a clash between the keep-marker carry and the wiring fold, an open risk about `test-growth-guard` that the peer's code already settles, and a note question the run can settle itself.
