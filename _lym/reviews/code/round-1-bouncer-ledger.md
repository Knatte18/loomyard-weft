---
round: 1
ledger:
  - key: daemon-wakeups-backoff-new-exceptions
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: peer-join-lost-admission-rules
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: daemon-wakeups-current-file-list
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: pattern-md-missing-test-markers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fabric-boundary-destructive-guard-blind-spot
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: leaf-packages-lost-import-cap-reasons
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: fabric-boundary-local-tag-clause-widened
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-speed-sentences-too-short
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: check-test-unreadable-background-kind
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 has nine findings: two MEDIUM, six LOW and one NIT.
The reviewer reports that the rewrite keeps the rules in nearly every background file and that the size cap is built as asked.

The open items are mostly places where shortening changed what a background says:
a new exception to the backoff rule, lost admission rules, a lost bound and lost reasons, a widened clause and sentences cut too short.
The rest are a list of current files, missing `(test)` markers and a wrong finding kind in the background check.

Each finding's text states the result of its fix, so all are marked mechanical.
The peer-join item alone gates the round.
