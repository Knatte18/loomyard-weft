---
round: 1
ledger:
  - key: http-left-in-allow-protocol
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: header-and-slice-name-claim-network-free
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-bullet-says-every-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-comment-claims-unmade-prompt-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: every-credential-prompt-overclaims-ssh-tty
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found one departure from the board entry and a set of prose claims wider than the environment the diff sets.

The departure (F1) is that `GIT_ALLOW_PROTOCOL` keeps `ext` and `http`, so a plain-http hosted origin is still reached.
The parent rules on it: accept the wider list and reword the claims, or require `file` only and build a way to widen it per git command.

The other findings (F2-F5) are wording: network-freedom, "every test" and credential-prompt claims that overstate what is refused.
