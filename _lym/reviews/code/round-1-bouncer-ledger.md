---
round: 1
ledger:
  - key: dotnet-target-framework-skips-on-error
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: checkcleanedup-doc-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-says-require-dotnet-skips
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: emptiedrun-row-redundant-removal
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four local findings: F1 (`dotnetTargetFramework` still skips when a dotnet that runs errors), F2 (stale `checkCleanedUp` doc comment), F3 (change description misdescribes `requireDotnetTestPackages`) and F4 (redundant removal in the EmptiedRun row).
Each fix is a local correction whose result the finding text already fixes.
