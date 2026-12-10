---
round: 1
ledger:
  - key: lint-family-drops-crlf-overview-step
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: report-preamble-claims-git-process-saving
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d11-decision-numbers-vs-tooling-names-rule
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: dead-forgeraddlerun-counted-in-builder-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dead-ownerverdict-reexports
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: change-description-claims-not-borne-out
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wiring-pairhub-doc-misstates-own-copy-steps
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: await-file-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lym-shuttle-claude-literal-beside-constant
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: pusher-registration-duplicates-pair-hub-shape
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: unrequested-smoke-renames-and-rewording
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there was no earlier ledger to carry forward.
The review raised 11 findings, and each one maps to one key above:

| Key | Finding |
| --- | --- |
| lint-family-drops-crlf-overview-step | F1 |
| report-preamble-claims-git-process-saving | F2 |
| d11-decision-numbers-vs-tooling-names-rule | F3 |
| dead-forgeraddlerun-counted-in-builder-cap | F4 |
| dead-ownerverdict-reexports | F5 |
| change-description-claims-not-borne-out | F6 |
| wiring-pairhub-doc-misstates-own-copy-steps | F7 |
| await-file-header-stale | F8 |
| lym-shuttle-claude-literal-beside-constant | F9 |
| pusher-registration-duplicates-pair-hub-shape | F10 |
| unrequested-smoke-renames-and-rewording | F11 |

F9 cites the PATTERN entry `PATTERN-code-conventions`, so I relabelled it to BLOCKING `design`, and that relabel is the only reason the round continues.
F3 is the run parent's ruling to make: whether the change description names D-numbers or not. Its fix changes a decision, so it is marked `design-wrong`.
Every other fix is a local correction whose result the finding text already spells out.
