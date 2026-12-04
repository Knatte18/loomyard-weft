---
round: 2
ledger:
  - key: description-extra-failures-never-refuse
    rounds: [1]
    status: resolved
  - key: farm-proof-run-missing
    rounds: [1]
    status: resolved
  - key: dependency-stream-order-untested
    rounds: [1]
    status: resolved
  - key: repeated-farm-toolchain-language
    rounds: [1]
    status: resolved
  - key: farm-doc-partial-dependency-cache
    rounds: [1]
    status: resolved
  - key: frame-cap-refusal-dependency-language
    rounds: [1]
    status: resolved
  - key: overview-omits-extra-toolchains
    rounds: [1]
    status: resolved
  - key: hub-farm-toolchains-setting-unset
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: dotnet-lock-file-location
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: nil-spool-skips-staging-removal
    rounds: [1]
    status: resolved
---

Round 1 raised the missing test for dependency-stream order as its one gating item,
beside claims in the change description, the missing farm proof runs, a repeated toolchain language,
doc and refusal wording and a nil-spool branch.
Round 2 reports all of these resolved.
For the farm proof, both calls the decision record allows were made without running a test of this change,
and the review accepts the record's fallback of counting the in-tree tests as the proof.

Two LOW decision items stay open and wait on the run's parent:
the hub's own `gate.farm.toolchains` setting is unset,
and the .NET lock file sits outside `testdata` with no record entry approving the location.
