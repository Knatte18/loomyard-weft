---
round: 1
ledger:
    - key: paired-destination-counts-hubless-record
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gate-farm-doc-still-per-hub
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: background-join-lacking-package-notice-unseen
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: join-stamp-unlocked-concurrent-pairs
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-record-misreported-as-none
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: doc-go-farm-pairing-lost-subject
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: toolchain-note-stated-twice
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised seven findings. The BLOCKING one is that a farm machine record with an ssh but no listed hub still counts as paired, which refuses every later background join and pair without --ssh once a hub has moved farm machines. The other six are one doc rewrite, one open choice about where the lacking-package notice goes, a missing lock on the join stamp, a corrupt record reported as absent, and two doc-wording items. None has recurred, because this is the first round.
