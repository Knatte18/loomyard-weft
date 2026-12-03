---
round: 1
ledger:
  - key: runners-read-verb-state-from-runenv
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: gitrepo-updateref-unconditional-overwrite
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: weftendedbyorigin-opens-gitrepo-outside-reader
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: lockfree-fetch-escapes-remote-refs-lock-guard
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tracked-on-dirtiness-no-refusal-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: set-aside-tag-no-engine-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: per-call-readers-inside-a-run
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings; the first review has no earlier ledger to carry forward.
F1 to key `runners-read-verb-state-from-runenv`, F2 to `gitrepo-updateref-unconditional-overwrite`, F3 to `weftendedbyorigin-opens-gitrepo-outside-reader`, F4 to `lockfree-fetch-escapes-remote-refs-lock-guard`, F5 to `tracked-on-dirtiness-no-refusal-test`, F6 to `set-aside-tag-no-engine-test`, F7 to `per-call-readers-inside-a-run`.
Only F1 changes a design contract; the rest are local corrections the finding text fixes.
