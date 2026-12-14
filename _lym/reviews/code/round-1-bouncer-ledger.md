---
round: 1
ledger:
    - key: config-key-short-names-rust-hub-doc
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: keptpaths-drops-module-dir-named-target
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: narrowed-tier-way-forward-shrinks-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gate-template-says-rust-scoper-runs-whole
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: ambiguous-package-selector-fails-tier
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: patch-redirected-dependency-no-member-edge
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: target-source-outside-member-dir-wrong-owner
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: diff-only-line-says-tests-for-crate-scoper
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: narrow-scope-targets-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round. The review finds that the diff makes the change the board entry asks for, with nothing outside it.
The open work is one rule violation in the hub doc, edge cases in the Rust crate derivation (dropped `target` directories, ambiguous package names, patched dependencies, sources outside a member's directory), the reinterpretation's operator lines, stale text in the gate config template and one test to fold into a broader one.
