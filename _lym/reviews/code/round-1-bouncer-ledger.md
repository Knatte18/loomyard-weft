---
round: 1
ledger:
  - key: operator-run-program-under-scratch-build-ban
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: reading-block-v2-text-lost
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: glyph-audit-report-keeps-raw-output
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger) raised three findings.

- `operator-run-program-under-scratch-build-ban` (F1): `contracts/stencils/darn/darn-fragment-report.md` tells the writer to put an operator-run program under `.scratch/`, while `lym-build-places` in `internal/heddleengine/shipped.json` bans building there. The fix changes the procedure the stencil sets out.
- `reading-block-v2-text-lost` (F2): no surviving report quotes reading block v2, which the codex benches measure or build on.
- `glyph-audit-report-keeps-raw-output` (F3): `docs/research/glyph/glyph-audit-2026-10-17/report.md` still embeds per-fork and missed-file raw output.
