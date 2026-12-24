---
round: 1
ledger:
  - key: no-code-card-scope-unwritten-package-passes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-code-declared-bounds-omit-skipped-test-cases
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-code-skip-also-prints-empty-scope
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-carry-false-shared-build-miss-no-code-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: literal-scan-omits-runner-extensions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lackscode-comment-describes-other-package
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: rig-reset-doc-misses-direct-prime-change
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, all open: one MEDIUM, four LOW and two NIT.

The gating one is the card scope in a repository with no code.
`withoutCode` in `internal/gatecli/nocode.go` exempts explicit targets and scope `marked` but not `--card`, so a named but unwritten package runs nothing and passes.
The review traced this in the code and did not run it, and the expected targets in its proposed test are unverified.

The rest concern the declared bounds in `internal/gatecli/doc.go`, a second printed cause for a skipped tier, stale sentences on `carry: false` and `shared_build`, the literal scan, one comment and one test-rig doc.
