---
round: 1
ledger:
    - key: trial-report-body-records-later-code-change
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: webster-suite-passes-word-to-reed-attach
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1: the review reports the verb change itself as correct and matching the decision record.
Two documentation findings are open.

- `trial-report-body-records-later-code-change` (F1): lines 177-178 of `docs/research/area-trial-lyt.md` put the later refusal of a positional word into the report's body, which `PATTERN-research-preamble` keeps to the preamble and index entry.
- `webster-suite-passes-word-to-reed-attach` (F2): `tools/sandbox/SANDBOX-WEBSTER-SUITE.md:151` tells the reader to run `lym reed attach <guid>`, which is now refused.
