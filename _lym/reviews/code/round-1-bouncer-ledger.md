---
round: 1
ledger:
  - key: windows-script-section-still-describes-memory-raise
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: awaiting-join-unlinked-name-records-nothing
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-ask-before-question-lacks-awaiting-exception
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: peer-list-names-unregistered-feed-task
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-watch-misses-windows-script-without-distro-name
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-missing-step-line-overclaims
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: awaiting-join-result-omits-release-key-step
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: peer-join-and-start-help-too-broad
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: move-earlier-machine-steps-omit-windows-script
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-watch-comments-omit-missing-step
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round, with no earlier ledger.
The review approves the diff for the reported case: one join records the role, the Windows script starts the peer service, the farm window names the missing step, and an operator's `memory` stays.

The open items fall in three groups.
The awaiting WSL join: a request naming an unlinked machine still needs a second join, its result leaves out the release key step, and the peer list and farm view can mislead before the Windows script runs.
Text behind the change: the gate-farm document, the peer-join background file, the command help and the farm view comments.
Wording that claims more than was checked: the line for no missing step.

Only the awaiting join with an unlinked name asks the author to choose an approach.
