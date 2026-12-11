---
round: 1
ledger:
    - key: bug-hunt-runs-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: replace-whole-tests-open-handle-windows
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: replace-verb-writerecord-untested
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
---
Round 1 opened three findings.

- `bug-hunt-runs-preamble-not-updated` (F1): the diff fixes `arbiter-attempt-torn-record` and `decision-record-inplace-write` from the bug-hunt-runs study, but `docs/research/bug-hunt-runs.md`'s preamble outcome and the `docs/research/README.md` index entry still say nothing has acted on it. The finding spells out the replacement text, so the fix is mechanical.
- `replace-whole-tests-open-handle-windows` (F2): the new subtest in `TestArbiterAttempts` and `TestRestoreRecordReplacesTheFileWhole` hold the record open while a rename replaces it, which fails on Windows. The finding gives the exact rewrite (an `os.SameFile` check on stats taken before and after), so the fix is mechanical.
- `replace-verb-writerecord-untested` (F3): no test reaches the `writeRecord` closure in `newDecisionDeps`. The parent chooses between recording the gap and adding a tier1 row. Either choice is spelled out in the finding.
