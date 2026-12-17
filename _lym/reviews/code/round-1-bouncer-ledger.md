---
round: 1
ledger:
  - key: gitshim-doc-figures-from-different-setups
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: whole-commit-and-hooks-not-measured
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: board-asks-missing-from-candidates-not-taken
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: policy-refused-commit-log-loses-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none of them design-class or BLOCKING, so the loop converged.

- F1, `gitshim-doc-figures-from-different-setups`: internal/gitshim/doc.go:25 sets a host-part figure beside a whole-commit figure taken under another setup, without saying so.
- F2, `whole-commit-and-hooks-not-measured`: the change description gives host-side figures only. The run's parent has to choose between accepting that and having the whole-commit figures measured.
- F3, `board-asks-missing-from-candidates-not-taken`: the "Candidates not taken" list omits one git process for the commit, logging after the answer, and keeping the walk's answer.
- F4, `policy-refused-commit-log-loses-reason`: the served-log line for a policy-refused commit records only the exit code, and the order and prefix of the refusal changed.
