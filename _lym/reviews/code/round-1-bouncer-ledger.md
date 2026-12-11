---
round: 1
ledger:
    - key: lym-overflow-rehomed-as-hand-move
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: first-session-client-decides-home
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cancelled-read-logged-as-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: rehomed-window-takes-last-order-key
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: newer-window-write-guard-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: read-queries-kwin-with-nothing-to-rehome
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-kwinplace-line-omits-read
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-understates-dobby
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings on the timed read that homes a hand-moved window.
The two that gate are both about the read recording a home the operator did not choose:
lym's own overflow or retile seating taken as a hand move, and another client's window standing in for the entry's window.
The rest cover a cancelled read, tile order after a rehome, an untested write guard, needless KWin queries, the overview line and the change description's blast radius.
Each finding's text states the correction to make.
