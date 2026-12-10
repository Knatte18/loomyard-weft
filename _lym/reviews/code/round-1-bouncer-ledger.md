---
round: 1
ledger:
    - key: empty-subsection-filter-merge-bypass
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: required-filter-silent-passthrough
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: include-origin-joined-to-cwd
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: closed-area-hook-unreachable
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: sandbox-suite-f16-stale-chaining
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: rule-and-study-overclaim-overrides
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: emptied-process-disables-trusted-clean
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: valueless-trusted-entry-reemitted-false
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: shared-hook-rewritten-in-place
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: test-tag-unenforced-clause
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-omits-hooks-that-stop
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened all eleven keys, and none is resolved yet.

The core design risk sits in gitexec's override builder, internal/gitexec/confine.go and repoconfig.go.
An empty-named filter or merge driver is a full bypass (F1).
The `required=false` override trades a loud failure for silent plaintext commits (F2), and its fix changes the override contract, so it needs a fresh review.
Include stamps are resolved against cwd and not the worktree root (F3).
The F7 fix adds a new refusal, which is a contract change.
F4 waits on the parent's choice: accept that the hook does not run in a closed area, or add a read and exec grant with a host-side install.
Everything else is a wording or local mechanical correction: sandbox suite F16, the PATTERN/README/study overclaim, the valueless entry, the atomic hook write, the (test) tag clause, and the change description's note on hooks that stop running.
