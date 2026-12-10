---
round: 1
ledger:
    - key: runpusher-cut-scenario-rules-without-tier0-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: loomcore-duplicates-plan-file-constant-and-pattern
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: loomcore-risk-refusals-one-test-each
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: study-preamble-overstates-hub-only-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, with four findings open.

- The parent push gate while the parent is owned elsewhere, and the skip of a dropped run's landing, lost their only coverage when hub scenarios were cut.
- `internal/loomcore` redeclares the plan overview file name and copies the plan card file pattern.
- Two risk budget refusals each have a test of their own.
- The speed study's preamble and its README entry overstate how many of the moved rules were tested only through a hub.
