---
round: 1
ledger:
  - key: summary-omits-unrun-filelength-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: llm-driver-reading-covers-step-only
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: runlock-probe-refuses-concurrent-step
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: none-marker-delays-later-strand-revive
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: doc-comments-lean-on-passwatchesnothing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-drops-waking-sentence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 was the first round and has no prior ledger. It raised six findings: one MEDIUM consistency, one LOW design, two LOW decision and two LOW consistency. There was no BLOCKING finding and no gating finding at MEDIUM or worse, so the loop converged.
