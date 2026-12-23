---
round: 1
ledger:
    - key: stand-in-study-outcome-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: fault-study-still-says-not-acted-on
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: anchor-wait-test-misses-pass-check
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ended-removal-verdict-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: anchor-move-failure-stops-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-names-wrong-cover-for-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-says-tests-not-run
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first: seven findings, all open.

- **Research records (BLOCKING, two).** The stand-in study and the test-cut fault study, with their entries in `docs/research/README.md`, do not reflect that this cut acts on them.
- **Kept tests (MEDIUM, three).** The cut's kept tests in `internal/fabriccli` leave the anchor move's pass wait and failure stops, and the local removal of an ended run, unguarded.
- **Change description (LOW, two).** `_lym/landing/summary.md` names a test that does not cover a deleted refusal, and says the tests were not run.

The review rejected several other candidates, among them the untested reading of the hibernate request and two inaccuracies in a commit message that cannot be amended.
