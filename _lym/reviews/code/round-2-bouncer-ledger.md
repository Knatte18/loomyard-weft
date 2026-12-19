---
round: 2
ledger:
  - key: unrowed-interpreters-hardcoded-in-shellguard
    rounds: [1]
    status: resolved
  - key: rows-reads-package-level-language-table
    rounds: [1]
    status: resolved
  - key: python-row-switch-off-advice-contradicts-foreign-script-row
    rounds: [1]
    status: resolved
  - key: mistyped-scoper-refuses-every-launch
    rounds: [1]
    status: resolved
  - key: change-description-door-and-python-claim
    rounds: [1]
    status: resolved
  - key: unknown-language-hubs-refused-every-interpreter
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: parse-admits-shared-script-interpreter
    rounds: [1]
    status: resolved
  - key: codex-overview-omits-foreign-script-row
    rounds: [1]
    status: resolved
  - key: interactive-exemption-untested
    rounds: [1]
    status: resolved
---
Round 1 raised nine findings, two of them BLOCKING, on where the interpreter data lives.
Round 2 found eight of them settled: seven fixed, and the mistyped-scoper one withdrawn because the launch was already refused before this diff.

One key stays open.
A ruling chose that a hub whose language row lists no source extension (the `none` row) gets no foreign-script row, and the code still adds it for any named row.
The texts describing the row and the tests need to follow the ruling.
