---
round: 1
ledger:
  - key: testsandboxverbs-doc-stub-tenter-unconditional
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised one finding (F1): the `TestSandboxVerbs` doc comment in `internal/hardencli/cli_integration_test.go` says a stub tenter is first on PATH without saying this holds only on Linux.
The review gives the replacement line, so the fix is mechanical.
No gating finding, no earlier ledger.
