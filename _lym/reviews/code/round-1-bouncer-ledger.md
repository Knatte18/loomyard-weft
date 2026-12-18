---
round: 1
ledger:
  - key: embed-scan-parse-error-refuses-instead-of-whole
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: scope-own-descriptions-omit-embed-test-packages
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened two keys.

`embed-scan-parse-error-refuses-instead-of-whole` (F1, gating): in `internal/impactset`, a read or parse error from the embed scan comes back as a plain error, which gatecli turns into a refusal.
The finding asks for the Whole fallback that the other unreadable inputs already use, and for skipping files whose names start with `_` or `.`.

`scope-own-descriptions-omit-embed-test-packages` (F2): a stderr line, doc comments, a template comment and `docs/overview.md` still say a narrowed call runs the changed packages alone.
