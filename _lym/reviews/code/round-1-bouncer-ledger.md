---
round: 1
ledger:
  - key: summary-after-figures-not-tied-to-named-tier2-call
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding, F1, at `_lym/landing/summary.md:10`.
The summary reports 174 processes and 138 git calls after the change, but no lym verb ties those figures to the tier2 farm call on tip `e7f0057c3` that the record names.
`lym gate report` shows them as the package's tier 1 latest, while its tier 2 latest reads 317 and 268.

The review asks the run's parent to choose: confirm that the named tier2 call measured 174/138 and keep the table, or name in the summary the call the after column came from.
The fix is marked mechanical because either outcome is a local correction to the summary and changes no design.
The reviewer reported no problem with the code diff.
