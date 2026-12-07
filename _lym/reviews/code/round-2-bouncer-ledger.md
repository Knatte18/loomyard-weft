---
round: 2
ledger:
  - key: rename-checks-key-name-from-literals
    rounds: [1]
    status: resolved
  - key: rename-check-missing-hub-env
    rounds: [1]
    status: resolved
  - key: unchecked-hub-no-check-no-report
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: weaver-stuck-reason-clips-check-output
    rounds: [1]
    status: resolved
  - key: config-template-doc-misses-rename-checks
    rounds: [1]
    status: resolved
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
  - key: signal-killed-check-reads-as-exit-code
    rounds: [1]
    status: resolved
---
Round 1 reviewed the new `language.rename_checks` runnability check.
Round 2 found its key naming, check environment, refusal text, doc comment, change description and signal wording settled.

One point stays open: a hub that lists a rename tool but no check of it gets no report before a symbol Rename starts.
Round 1 filed it as a decision for the run's parent.
Rulings then put a non-refusing warning in scope, so round 2 files it as a design finding.
The review says the fixer report gave the point no disposition and the code was unchanged on it.
