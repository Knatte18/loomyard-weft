---
round: 1
ledger:
    - key: grants-filename-literal-repeated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: policy-compare-hand-listed-fields
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tenter-network-doc-predates-template
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: failure-message-hides-pointer-content
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised four findings, all open. F1 (BLOCKING) repeats the `grants.yaml` literal instead of using `grantsFileName`. F2 (MEDIUM) compares a hand-listed field set instead of the whole `tenter.Policy`. F3 (LOW) leaves `docs/tenter-network.md` out of step with the shipped template. F4 (LOW) formats the failure message with `%+v`, which prints pointer addresses. Each finding's text already fixes its correction, so all four are mechanical.
