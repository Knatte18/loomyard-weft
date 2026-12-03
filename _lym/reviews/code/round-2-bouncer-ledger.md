---
round: 2
ledger:
  - key: research-preamble-still-calls-dotnet-fault-open
    rounds: [1]
    status: resolved
  - key: tier2-farm-dotnet-test-missing-without-recorded-drop
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: toolchain-mode-walk-follows-symlink
    rounds: [1]
    status: resolved
  - key: unopenable-kept-toolchain-refusal-dead-way-forward
    rounds: [1]
    status: resolved
  - key: farmserve-package-doc-omits-kept-copy-repair
    rounds: [1]
    status: resolved
---
Round 2 resolved the research preamble item and the three local points in `internal/farmserve`.
The one open item is the tier2 farm .NET test: the parent ruled it in scope, the round-1 fixer deferred it as held,
and the round-2 review carries it as a `scope` finding.
The review notes as unverified whether such a test on a test-started farm would fail on the code before the change.
