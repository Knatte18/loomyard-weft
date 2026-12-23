---
round: 1
ledger:
  - key: credit-line-spellings-pass-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: wrapped-commit-passes-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: quoted-mention-refused-comment-overclaims
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: amend-go-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review found that the diff builds what the board entry asks for.
The open items are a small widening of the credit line pattern to admit a JSON-escaped tab, comments and one change description sentence that should state the row's limits accurately, and a stale file header.
Each finding's text fixes the result of its own correction.
The reviewer rejected widening the shared command prefix, since every command row uses it.
