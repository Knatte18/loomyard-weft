---
round: 1
ledger:
  - key: card16-moved-tests-keep-lym-uses
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: card11-guard-refusal-trigger-undefined
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card9-release-answer-via-farm-channel
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card18-forced-command-unknown-role
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: card8-layoutof-test-caller-missed
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: card16-atomic-write-mode-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card8-protocol-doc-keeps-moved-layout
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all open.

Two themes. First, the move's compile path: test files that move or whose callees are retyped still use things the new module or signature does not offer (cards 16 and 8). Second, contracts between cards that do not line up: the stand-in's guard refusal (cards 10, 11, 15), the ownership of the release answer frame (card 9 against the overview's channels-by-name decision) and the forced-command role (cards 11 and 18). Two smaller points concern a file mode (card 16) and a package doc (card 8).

Card 18's forced-command finding is marked design-wrong because the review offers two different role contracts and does not fix which one holds.
