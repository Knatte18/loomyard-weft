---
round: 1
ledger:
  - key: all-targets-slash-switch-split
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: all-targets-blank-runs-nothing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dotnet-hub-farm-advice-vs-results-trx
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the reviewer found that the diff makes the requested change, one invocation per project for a whole run under the `dotnet` scoper, with the green record judging a module's invocations together.
The open points are in the split rule in `scopeInvocations` (slash-spelled switches, a blank value) and in one sentence of `docs/dotnet-hub.md` about farm runs.

The reviewer rejected one point: a value naming several projects together with an option still goes into one command and fails with `MSB1008`.
It failed before the change too, fails loudly, and the guide says so.
