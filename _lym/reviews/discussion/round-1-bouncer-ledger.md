---
round: 1
ledger:
  - key: drift-defer-refused-by-child-caller-check
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: slug-unbounded-caller-text-escapes-hub
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: detached-driver-inherits-caller-strand-name
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dash-payload-parsed-as-flag
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: guard-category-keys-writable-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: os-root-escape-fact-misstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lym-root-exposes-unstated-state-files
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: child-env-names-caller-hub-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untented-admission-differs-from-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The defects cluster where a tented caller's text or name reaches the untented host child: the slug, a payload opening with `-`, the strand name carried into a detached driver, and an admitted `drift defer` row that the child itself refuses.
The other open items concern what stays writable through config (Guard-category keys), what the `.lym/` read root exposes, and three statements that do not match the code or tool behaviour.
