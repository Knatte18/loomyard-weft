---
round: 1
ledger:
  - key: unrelated-allowlist-commit
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: empty-common-dir-render
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: render-doc-comment-misstates-count-alone
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings, none gating.
F1 is the allowlist commit for the account-directory trial binaries, deferred to the parent.
F2 is the empty common directory in the target-list renderer's `under` branch.
F3 is the renderer's doc comment misdescribing when the count stands alone.
