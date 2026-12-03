---
round: 1
ledger:
    - key: research-preamble-still-calls-dotnet-fault-open
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: tier2-farm-dotnet-test-missing-without-recorded-drop
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: toolchain-mode-walk-follows-symlink
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unopenable-kept-toolchain-refusal-dead-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farmserve-package-doc-omits-kept-copy-repair
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.
The gating item is the research study's preamble and index outcome, which `PATTERN-research-preamble` requires the change to update.
The missing tier2 farm test waits on a ruling by the run's parent: record the drop, or build the test.
The rest are local points in `internal/farmserve`: the mode walk's symlink handling, the failure path for a kept toolchain, and the package doc.
