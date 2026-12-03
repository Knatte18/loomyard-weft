---
round: 2
ledger:
  - key: hub-side-language-branches
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dotnet-sdk-read-from-listener-cwd
    rounds: [1]
    status: resolved
  - key: unrestored-dotnet-project-sent-to-farm
    rounds: [1]
    status: resolved
  - key: disk-readonly-assertion-loosened-without-trailer
    rounds: [1]
    status: resolved
  - key: robustness-fixes-outside-board-entry
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: child-marker-token-untested
    rounds: [1]
    status: resolved
  - key: nuget-marker-last-install-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-narrow
    rounds: [1]
    status: resolved
  - key: dependency-walk-fails-whole-on-one-file
    rounds: [1]
    status: resolved
  - key: farm-vstest-counter-not-reset-per-invocation
    rounds: [1]
    status: resolved
  - key: exact-version-per-helper-test
    rounds: [1]
    status: resolved
  - key: farm-language-narrow-test
    rounds: [1]
    status: resolved
  - key: lymfarm-doc-names-go-directory
    rounds: [1]
    status: resolved
  - key: farmserve-run-doc-names-go-directory
    rounds: [1]
    status: resolved
  - key: gatecli-farm-run-doc-go-only
    rounds: [1]
    status: resolved
  - key: gatecli-stale-go-and-modules-comments
    rounds: [1]
    status: resolved
---
Round 1 put the gating weight on the language seam, with further findings on which .NET runs go to the farm, on tests, on stale docs and on a scope question.

Round 2 reports the code findings fixed.
Two keys stay open.
`hub-side-language-branches` is now only the change description's incomplete recipe for adding a language, at LOW.
`robustness-fixes-outside-board-entry` waits for the run's parent to rule the five fixes in scope or split them out;
a ruling that keeps them also needs a `Loosened-Check` trailer for the tolerance `RestartListener` widens in `TestUpdate`.

The review also lists unraised observations under Rejected, on the dependency walk, the restore-state check and NuGet audit on a farm run.
