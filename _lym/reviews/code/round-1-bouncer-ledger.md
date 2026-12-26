---
round: 1
ledger:
    - key: no-change-halt-tested-only-against-stand-in
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: evaluation-profile-inherits-hub-report-dir
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
---
Round 1 opened two findings.

- `no-change-halt-tested-only-against-stand-in` (F1): the halt's verdicts are asserted over a hand-written changed-path function in `internal/loomrecipe/darnrecipe_test.go`, and no test runs the row over the real reader `taskChangedPaths`. The review's fix moves the verdict assertions onto the pair-hub history test in `internal/loomcli`.
- `evaluation-profile-inherits-hub-report-dir` (F2): the evaluation profile in `internal/runprofile/template.yaml` does not empty `darn.report_dir`, so a hub that sets it has the writer commit a report that the new row then halts on. The review's fix empties the key in the profile, its test row and the package doc.
