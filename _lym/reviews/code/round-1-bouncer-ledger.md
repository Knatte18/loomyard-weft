---
round: 1
ledger:
  - key: leftover-deploy-cell-override-refuses-writes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: area-only-code-left-without-user
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: creel-peers-doc-claims-removed-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: orchcli-doc-omits-hub-stop-button
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened five findings.

- The removed `deploy` settlement-table row leaves a stored `beam.autonomy_cells.deploy@<level>` override that names no cell, so the beam config write check refuses writes (F1).
- Helpers that only the area code used remain without a production caller (F2).
- Two doc comments, in `creelengine` and `orchcli`, disagree with the behaviour or stencil they describe (F3, F4).
- The landing summary's blast radius names less than the diff can break (F5).

The review rejected concerns about the `two-way` door label, leftover area files and registry, the two reed and land commits, and the research preambles.
