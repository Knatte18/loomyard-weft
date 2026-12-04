---
round: 1
ledger:
    - key: apt-recordings-dir-named-twice
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised one finding (F1).
The apt-get recordings directory is named by `aptRecordingsDir` in `internal/testkit/farmkit/apt.go`
and again in `internal/farmserve/apt_integration_linux_test.go`, against `PATTERN-code-conventions`.
The review gives the fix: one exported accessor in `farmkit`, and the `farmserve` constant deleted.
