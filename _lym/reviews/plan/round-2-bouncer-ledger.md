---
round: 2
ledger:
    - key: runprofile-redeclares-motif-module
      rounds:
        - 1
      status: resolved
    - key: card4-search-misses-loomcli-sites
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: card8-failed-walk-uses-hubwide-drift
      rounds:
        - 1
      status: resolved
    - key: d5-editor-save-accepts-old-name
      rounds:
        - 1
      status: resolved
    - key: card6-moved-lines-omit-file
      rounds:
        - 1
      status: resolved
    - key: card6-dry-run-reports-moved-and-removed
      rounds:
        - 1
      status: resolved
    - key: card4-bundles-prose-only-targets
      rounds:
        - 1
      status: resolved
    - key: card9-failed-walk-asserts-created-jacquard-local
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised seven findings; round 2 resolved six of them.
The Sketch-level ruling on editor saves (D5) was settled by an added entry and Card 8 now carries the check.

Two keys are open.
`card4-search-misses-loomcli-sites` still lacks one site, `runprofile#ReinterpretJacquardBlocks`, now at LOW.
`card9-failed-walk-asserts-created-jacquard-local` is new in round 2 and BLOCKING: it regresses the fix to the failed-walk step of `card8-failed-walk-uses-hubwide-drift`, whose first walk already creates the pair's `jacquard.local.yaml`.
Both fixes are local text corrections the findings spell out.
