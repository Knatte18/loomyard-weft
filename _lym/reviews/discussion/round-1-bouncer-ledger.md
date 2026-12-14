---
round: 1
ledger:
    - key: language-rows-machine-block-undecided
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: command-route-commands-and-prerequisites
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: apt-candidates-queried-before-update
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: claude-unchecked-on-empty-registry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: terminal-test-bound-overstated
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: presence-rule-and-path-extension
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unloadable-hub-exits-zero
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: unpinned-package-and-installer-facts
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: login-status-member-already-exists
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: below-floor-apt-candidate-installed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: toolchain-name-matching-no-row
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: account-registry-seed-write-unnamed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: moved-installer-directory-reads-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: survey-status-after-one-gap
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round: 14 findings, all new.

The weight is on the install design in `decision-record.md`.
The python, typescript and dotnet rows have no decided machine block.
The command route's commands, downloader and shell are not decided.
The order of the apt query and update, the presence and PATH rules, the terminal test's bound, the Claude check on a new machine and the sources for tool facts are also open.

The rest are smaller gaps: hub load and toolchain-name handling, one reuse of an existing member, an unnamed write, installer directory variables and the survey's status.
