---
round: 1
ledger:
    - key: start-stamp-check-cannot-fail
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: llm-start-refusal-not-tied-to-reed-up
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised two findings, both in `TestLoomFailedReedUpRefuses`.
F1 (`start-stamp-check-cannot-fail`): the folded resume subtest stamps the hub first, so the stamp check after a refused start proves nothing.
F2 (`llm-start-refusal-not-tied-to-reed-up`): `requireStartRefusal` accepts any `ok:false`, so an earlier owner or act-rule refusal would pass.
Both fixes are local test edits whose text the review already fixes.
