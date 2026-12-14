---
round: 1
ledger:
    - key: viewcli-test-hand-writes-shed-records
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: ended-runs-fill-inbox
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unknown-halt-class-panics-panels
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: filter-links-drop-other-filters
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farm-listener-read-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: a5-pull-request-read-untested
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: precondition-halt-shows-earlier-facts
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: wait-by-design-listed-as-held-halt
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: notice-age-is-marker-mtime
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overdue-ask-negative-due-in
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-clock-ahead-negative-bar
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: a6-omits-prime-asking-sessions
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: dobbyengine-doc-drops-invariant
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: two-row-hubs-tile-not-one-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised 14 findings, all open: 1 BLOCKING, 5 MEDIUM, 8 LOW.

- **Gating.** The `viewcli` test seeds shed's run status by hand, ended runs still produce inbox items, an unknown halt class panics the hubs and inbox panels, and the live farm listener read has no test.
- **Waiting on a choice.** The A5 pull-request read has no end-to-end test, and `PATTERN-github-auth` bars `viewcli` from the record's only writer. The parent chooses between accepting split coverage and adding a test-support writer.
- **Fixes that may not be possible as written.** The review marks as unverified both driving a real `Shed` to a blocked state from a `viewcli` test and using the `farmkit` listener in `hubview`'s tests.
