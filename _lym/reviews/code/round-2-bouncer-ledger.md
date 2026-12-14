---
round: 2
ledger:
    - key: viewcli-test-hand-writes-shed-records
      rounds:
        - 1
      status: resolved
    - key: ended-runs-fill-inbox
      rounds:
        - 1
      status: resolved
    - key: unknown-halt-class-panics-panels
      rounds:
        - 1
      status: resolved
    - key: filter-links-drop-other-filters
      rounds:
        - 1
      status: resolved
    - key: farm-listener-read-untested
      rounds:
        - 1
      status: resolved
    - key: a5-pull-request-read-untested
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: precondition-halt-shows-earlier-facts
      rounds:
        - 1
      status: resolved
    - key: wait-by-design-listed-as-held-halt
      rounds:
        - 1
      status: resolved
    - key: notice-age-is-marker-mtime
      rounds:
        - 1
      status: resolved
    - key: overdue-ask-negative-due-in
      rounds:
        - 1
      status: resolved
    - key: farm-clock-ahead-negative-bar
      rounds:
        - 1
      status: resolved
    - key: a6-omits-prime-asking-sessions
      rounds:
        - 1
      status: resolved
    - key: dobbyengine-doc-drops-invariant
      rounds:
        - 1
      status: resolved
    - key: two-row-hubs-tile-not-one-line
      rounds:
        - 1
      status: resolved
    - key: viewcli-test-hand-writes-beam-config
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 14 findings (1 BLOCKING, 5 MEDIUM, 8 LOW).
Round 2 reports 13 of them resolved and raises 2 findings (1 BLOCKING, 1 MEDIUM).

- **Gating.** The `viewcli` halted-run fixture, `seedHaltedRun`, now takes shed's records from shed's own writers but still hand-writes the beam config file, against `PATTERN-test-stand-ins`.
  The review names the replacement, `configengine.Set` over `dobbyengine.ConfigSpec()`, and marks two points unverified: whether the level is read without a Bolt commit, and whether the test still fails once the level read is broken.
- **Waiting on the parent.** No test runs `readPullRequest`.
  The arbiter accepted split coverage (`arbiter-r1-802cd0`); the parent holds the finding and chooses between that and a test-support writer of the pull-request record.
