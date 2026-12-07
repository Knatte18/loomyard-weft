---
round: 1
ledger:
    - key: npm-lock-recording-no-contract-test
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: lock-test-pins-rolldown-not-esbuild-rollup
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: digest-mismatch-error-omits-lock-entry
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: null-platform-list-skips-entry
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hub-node-arch-misnames-little-endian
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-dependency-root-doc-settings-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: language-header-omits-run-preparation
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round.
The blocker is the recorded npm lock, which lacks the contract test and sources file that PATTERN-test-stand-ins asks for.
One decision finding asks the parent whether the test may pin rolldown and lightningcss in place of esbuild and rollup.
The rest are small corrections in the tarball fetch, the platform selection and two comments.
