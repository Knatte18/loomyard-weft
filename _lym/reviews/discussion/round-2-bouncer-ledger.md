---
round: 2
ledger:
    - key: language-rows-machine-block-undecided
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: command-route-commands-and-prerequisites
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: apt-candidates-queried-before-update
      rounds:
        - 1
      status: resolved
    - key: claude-unchecked-on-empty-registry
      rounds:
        - 1
      status: resolved
    - key: terminal-test-bound-overstated
      rounds:
        - 1
      status: resolved
    - key: presence-rule-and-path-extension
      rounds:
        - 1
      status: resolved
    - key: unloadable-hub-exits-zero
      rounds:
        - 1
      status: resolved
    - key: unpinned-package-and-installer-facts
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: login-status-member-already-exists
      rounds:
        - 1
      status: resolved
    - key: below-floor-apt-candidate-installed
      rounds:
        - 1
      status: resolved
    - key: toolchain-name-matching-no-row
      rounds:
        - 1
      status: resolved
    - key: account-registry-seed-write-unnamed
      rounds:
        - 1
      status: resolved
    - key: moved-installer-directory-reads-missing
      rounds:
        - 1
      status: resolved
    - key: survey-status-after-one-gap
      rounds:
        - 1
      status: resolved
---
Round 1 raised 14 findings, weighted on the install design in `decision-record.md`.
Round 2 raised 3 and resolved 11 of the round-1 keys.

Three keys stay open:

- The command route: a machine with apt's cargo never gets rustup, and piped installer commands hide a failed download.
- The rows with no install route: presence on PATH does not judge whether the hub accepts the toolchain, and the record states no such bound.
- Tool facts: noble's tmux version is still recorded as unconfirmed although `internal/toolfloor/doc.go` pins it.

The round-1 ledger had recorded the first two as `resolved`. The round-2 review holds them open, so their rounds now read 1 and 2.
