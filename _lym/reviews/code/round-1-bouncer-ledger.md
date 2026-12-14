---
round: 1
ledger:
    - key: tests-hand-write-module-stand-ins
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-session-path-replaced-not-prefixed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: refused-commit-a-leaves-stage
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: hookspath-devnull-fails-commit
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: instructions-name-refused-git-forms
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: git-stage-synonym-passed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: quiet-flag-ignored-on-commit-reset
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tracking-checkout-creates-branch-passed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: pathspec-env-vars-ignored-on-add
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stage-fails-on-vanished-directory
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opened ten keys.
The gating ones are the hand-written test stand-ins (BLOCKING), the replaced session `PATH`, the stage a refused `commit -a` leaves behind, and `core.hooksPath=/dev/null` failing forwarded commits.
Three of the fixes change an approach or mechanism the plan set, so their new text needs a fresh review.
Several of the others are one pattern: the shim reads some spelling, flag, setting or variable differently from git.
The review left two points unverified in its fix texts: whether the `shuttleengine` tests run under a hermetic state home, and whether a locally made archive tag is already in the code store.
