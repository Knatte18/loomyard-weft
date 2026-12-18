---
round: 1
ledger:
  - key: fragment-includes-only-in-three-readers
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: seatengine-include-error-says-one-level
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: default-engine-doc-names-one-reader
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (review verdict APPROVED), no gating finding.

- `fragment-includes-only-in-three-readers` (F1): only ReadRubric, the Bouncer and the arbiter resolve fragments. Other production readers still use plain `stencilstore.Read`. Accepting that or widening it is the parent's call; the review does not say the design is wrong.
- `seatengine-include-error-says-one-level` (F2): the error and doc line in `internal/seatengine/table.go` still describe one-level includes. Reword them and keep the check.
- `default-engine-doc-names-one-reader` (F3): the `Env.DefaultEngine` comment in `internal/shedrecipe/recipe.go` names only MultiLLM seats.
