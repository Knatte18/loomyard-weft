---
round: 3
ledger:
    - key: battencli-not-restructured
      rounds:
        - 1
      status: resolved
    - key: fabriccli-verb-runs-not-folded
      rounds:
        - 1
      status: resolved
    - key: unwired-pair-remove-check-dropped
      rounds:
        - 1
      status: resolved
    - key: study-outcome-names-only-battencli-open
      rounds:
        - 1
      status: resolved
    - key: anchor-test-docs-describe-shared-hub
      rounds:
        - 1
      status: resolved
    - key: remove-scenario-doc-contradicts-shared-copy
      rounds:
        - 1
      status: resolved
    - key: description-cost-figures-unsourced
      rounds:
        - 1
      status: resolved
    - key: scenario-headers-say-one-hub
      rounds:
        - 1
      status: resolved
    - key: after-figures-predate-final-tree
      rounds:
        - 2
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened eight keys. All eight stay resolved.

The one open key is `after-figures-predate-final-tree`. The after figures (fabriccli 4,720, battencli 9,300) come from tree 9c7c8085e. Commit 4efe57576 restored the `remove` run and moved the dobby readings test to a template copy after that run.

The arbiter ruled that the figures stay and the wording names their tree. Round 3 finds that the study outcome, the index entry and `summary.md` still do not say so. The fix is wording only.
