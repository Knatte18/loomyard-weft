---
round: 2
ledger:
  - key: non-farm-integration-tests-not-rewritten
    rounds: [1, 2]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: research-study-preamble-and-index-not-updated
    rounds: [1, 2]
    status: resolved
  - key: farmbar-fact-collection-rows-removed
    rounds: [1, 2]
    status: resolved
  - key: listener-drain-cause-test-deleted
    rounds: [1, 2]
    status: resolved
  - key: listen-refusals-and-listener-start-unreached
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: status-flow-rewrites-served-gate-config
    rounds: [1, 2]
    status: resolved
  - key: summary-calls-dotnet-crash-unrelated
    rounds: [1, 2]
    status: resolved
  - key: summary-after-runs-not-comparable
    rounds: [1, 2]
    status: resolved
  - key: maystartlistener-doc-describes-caller
    rounds: [1, 2]
    status: resolved
---

Round 1 raised nine findings; round 2 resolved seven of them and left two open.

`non-farm-integration-tests-not-rewritten` stays BLOCKING.
The range still moves only the farm decisions, and the change description's times miss the Goal's targets.
The fixer deferred it, so the parent chooses between opening the rewrite and accepting the reached figures.

`listen-refusals-and-listener-start-unreached` narrowed to the two corrupt-token listen refusals, a truncated token and a non-hex one, in `TestFarmListenAuthenticatesTheFarm`.
The other refusals and the no-listener checks are back.

The research preamble and index, the `TestFarmBar` rows, `TestListenerDrainCause`, the gate slot config, the crash bullet, the runs table and the `MayStartListener` doc are resolved.
