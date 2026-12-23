---
round: 1
ledger:
    - key: branch-delete-gate-equal-tree-as-landed
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: own-landing-rejected-as-earlier-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: chain-ancestry-rule-reaches-non-merge-tasks
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: summary-overstates-teardown-read
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: emptydiff-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger): five findings, all open.

The review reports the landing itself fixed for a merge task whose merge changes no file.
Two gating points remain.
The guards before the local and origin branch delete (`checkUnlandedWork`, `checkUnlandedRemoteTip`) still compare trees through `mergeChangesNothing`.
`ownLandingCommit` asks whether the task branch holds the found commit now, not whether it held it before the run's merge-ins.

The three LOW findings cover the reach of the chain's ancestry rule, the change description in `_lym/landing/summary.md`, and the `EmptyDiff` field comment.
