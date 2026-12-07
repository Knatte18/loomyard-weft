---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Part 1 is made as proposed, at tier1 over a scripted lease with no farm started. Part 2 moves and drops no step: each step of the five named live-hub tests asserts on what a spawned command received, or on slots, processes, files or git state, which a gatecore row cannot show. The change description names what each of those tests shows."
  - id: F3
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- **F1, fallback rows** (`cdba76bd7`): the two shared-build crash rows, the resource-shortage row and the five refused or no-verdict budget re-run rows run in the new `TestFallbacksOverAScriptedFarm`.
  It uses the package's `scriptedLeaser` and a `scriptedLease` over `endedLease`, with a hub and no listener or farm server, under `lightTreeUnits`.
  The local executor stays real, so these rows still start a shell.
  The runner-crash row and the on-farm budget re-run stay on the live farm.
  The rows' assertions are unchanged.
- **F1, live-hub flows**: read `TestGateTest_LiveFlowsOverOneHub`, `TestGateTest_ScopeFlows`, `TestGateTest_DotnetBuildStep`, `TestGateTest_FailureAndObserverFlows` and `TestGateTest_PackageBudget`.
  The change description now lists what only a live hub shows in each, and says the package's other hub tests were not examined step by step.
- **F3**: the Design decisions sentence now says which light trees had their share halved and which quartered.
- **F10**: option (a) of the review. The change description says the paired runs were on `69860393c`, before later commits moved farm rows off the live farm.
  No paired run was made on the final code, since the before side needs a build of `239b08d26`.
- **Self-check follow-up** (`2f0301d5c`): three doc comments that still named the real or listener's farm.

Checks run:

- `TestFallbacksOverAScriptedFarm` and `TestFarmLeaseFlowsOnOneLiveFarm` passed at tier1 through `lym gate test` on the code of `cdba76bd7`.
  Only doc comments changed after it; `go vet -tags tier1 ./internal/gatecli` passed on them.
- Red-check of the moved rows, each break restored afterwards:
  - With the shortage branch of `farmRerunCause` disabled, the local fallback of `rerunOnFarm` skipped and the rerun's build failure ignored, the shortage row, the budget re-run rows and the failing-build row failed.
  - The passing-build row survived those breaks. With the rerun's build removed it failed, on two run records where it wants three.
- `lym loom validate-description` and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW, "final code" still named the `e328e33a8` runs: fixed.
- fix-consistency, LOW, the same "final code" sentence: fixed (same change).
- fix-consistency, LOW, `recordingLeaser` and `recordingLease` docs said "real": fixed.
- fix-consistency, LOW, `fallbackCase` doc said "the listener's farm": fixed.
- fix-affected-set, LOW, the live-hub list read as the whole set: fixed differently, by saying the other hub tests were not examined rather than examining them, since the finding named the five listed.
- fix-affected-set, LOW, the "final code" sentence: fixed (same change).

## Disputed

None.

## Deferred

None.

## Rulings

None.
