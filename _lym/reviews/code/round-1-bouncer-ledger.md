---
round: 1
ledger:
    - key: gaming-report-retry-no-backoff
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gaming-report-resets-peer-service-backoff
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gaming-verb-accepts-non-farm-wsl
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: farm-watch-unreadable-record-shown-as-unreadable-state
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: missing-cpu-number-fails-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-view-descriptions-omit-gaming-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: leave-comment-omits-kept-settings
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: first-preference-clear-comment-overclaims
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round. The review found the requested feature in place (settings, detection, CPU preference, lowered slots, farm window line) and reported eight findings, all open.

The gating three are the feed's report retry, the peer service treating each gaming report as an operator's change, and the verb's missing refusal on a WSL machine with no farm role. The other five concern the farm view's handling of an unreadable record, an unstated outcome for a CPU number the machine lacks, and three comment or documentation gaps.
