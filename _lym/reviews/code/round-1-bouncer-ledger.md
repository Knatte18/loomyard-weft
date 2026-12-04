---
round: 1
ledger:
  - key: research-preamble-stale-for-dotnet-live-trial
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: errorword-matches-msbuild-count-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: provision-dotnet-libs-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: error-line-narrowed-to-causeless-runs
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: tierfailedrun-two-narrow-tests
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farmserve-remembered-package-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gatecli-unparsed-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings: one BLOCKING and two MEDIUM design findings gate the loop.
The research preamble and index outcome for the live-trial study lag the change, the error-line regex picks up
MSBuild count lines, and the provision wiring for the .NET libraries has no pinning test.
The four LOW findings are a narrowing of the error line to cause-free runs, two narrow tests that one table could hold,
and two sets of stale docs.
