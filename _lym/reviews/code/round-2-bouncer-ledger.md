---
round: 2
ledger:
  - key: battencli-not-restructured
    rounds: [1]
    status: resolved
  - key: fabriccli-verb-runs-not-folded
    rounds: [1]
    status: resolved
  - key: unwired-pair-remove-check-dropped
    rounds: [1]
    status: resolved
  - key: study-outcome-names-only-battencli-open
    rounds: [1]
    status: resolved
  - key: anchor-test-docs-describe-shared-hub
    rounds: [1]
    status: resolved
  - key: remove-scenario-doc-contradicts-shared-copy
    rounds: [1]
    status: resolved
  - key: description-cost-figures-unsourced
    rounds: [1]
    status: resolved
  - key: scenario-headers-say-one-hub
    rounds: [1]
    status: resolved
  - key: after-figures-predate-final-tree
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 opened eight keys: two on scope (`battencli` not restructured, `fabriccli` verb runs not folded), one dropped exit-0 check, and five on text that did not match the change.
Round 2 reports all eight resolved. A parent ruling settled the `battencli` scope gap, and the description now gives reasons for what stays.

Round 2 opened one key. The after-run figures (fabriccli 4,720, battencli 9,300) were measured on tree 9c7c8085e, and commit 4efe57576 then restored a `remove` run in `PushAndUnwireATaskPair` and moved the dobby readings test onto a template copy.
The figures appear in the study outcome, its index entry and the change description.
Settling it takes the parent's decision: one more after run, or accepting the old figures with wording that says which tree they came from.
