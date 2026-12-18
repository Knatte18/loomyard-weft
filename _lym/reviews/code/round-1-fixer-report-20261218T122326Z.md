---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The step sits before the flow's parent push, not last: the chain step pushes the parent, after which nothing is owed. It also clears the failed-push record it wrote, since a standing record holds back that push."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1.** The pair slug step now drives `Env.GateFixer` after `wire`, on the pair and on the prime.
  `pairSlugOf` is reached only that way.
  The budget step reads `Env.Segments["Code-Review"]` after `wire`.
  The unreachable-origin owner rows go through `newLoomCLI().ownerOf`, reading this machine's own identity.
  No allowed entry injects the tent, so that case is dropped; `internal/loomcore`'s `ACommitInATentStaysLocal` row holds the decision.
  The review named four steps; `wiringRiskBudgetReachesEveryReader` also called `perchHardCap` directly, and now uses `lym loom circling continue`.
  The F1 commit carries the `Loosened-Check:` lines.
- **F2.** New step `ARefusedPushOfTheParentReadsAsRefusedWithItsWayForward` in `TestLocalLanding_FlowOverOneHub`.
  The parent push is still owed at that point.
- **F3.** Dropped the wall-time sentence from the change description.
- **F4.** Reads and wiring each ran alone three times and exited 0, at 847 and 623 git calls every time.
  The local landing family, which F2 changed, also ran three times at 1,084.
  The whole package reads 8,878.
  The change description and the study's outcome state these figures.
  The description no longer says the runs were on one host, since they ran on this machine and on a farm host, with equal counts.
- **F5, F6, F8.** Comment corrections.
- **F7.** Restored the earlier tasks' clauses in the report's outcome and the index entry, with this change's outcome after them.

### Red-check

With the covered code broken, these failed, and each break was then restored:

- Gate fixer step, with the wiring's `pairSlug` set to `""`: no refusal on the pair.
- Owner verdict step, with the unreachable branch returning an empty verdict: both rows failed.
- `RiskBudgetFollowsTheTaskChange` and the segment assertion of `RiskBudgetReachesEveryReader`, with `wire` discarding the risk budget: both read the layered budget.
- Circling assertion, with `perchHardCap` returning no raise route: the refusal lacked the route.
- Refused-push step, with `parentPushState` dropping the way forward: `WayForward` was empty.

The tree-scope and peers steps changed their entry only, not their assertions, and were not red-checked.

## Self-check

- fix-code-correctness, LOW, the record commit helper kept an unused `committer` parameter: fixed.
- fix-code-consistency, MEDIUM, the tree-scope step entered below `verifySource`: fixed.
- fix-code-consistency, LOW, the peers step called `peersVerb` directly: fixed, it now runs `lym loom peers`.
  Its `raddleCheckFor` call is left as it is: it is a deps constructor, whose result the wiring hands a shed.
- fix-proposal, LOW, the study's outcome read as if the earlier figure predated all template sharing: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
