---
round: 1
ledger:
    - key: validate-description-verb-literal-repeated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised one finding (F1): the verb name `validate-description` is a repeated literal, with a third copy added at `internal/loomcli/arm.go`, where PATTERN-code-conventions asks for one named constant.
The finding text fixes the result: one unexported constant used at every site.
